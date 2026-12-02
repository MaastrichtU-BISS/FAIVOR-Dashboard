<script lang="ts">
	import { createEventDispatcher, onMount } from 'svelte';
	import type { UiValidationJob } from '$lib/stores/models/types';
	import { FaivorBackendAPI, type ComprehensiveMetricsResponse, type CalibrationResponse } from '$lib/api/faivor-backend';
	import type { FullJsonLdModel } from '$lib/stores/models/types';
	import ROCCurveChart from '$lib/components/charts/ROCCurveChart.svelte';
	import PRCurveChart from '$lib/components/charts/PRCurveChart.svelte';
	import ReliabilityDiagramChart from '$lib/components/charts/ReliabilityDiagramChart.svelte';
	import MetricsRadarChart from '$lib/components/charts/MetricsRadarChart.svelte';
	import ThresholdMetricsChart from '$lib/components/charts/ThresholdMetricsChart.svelte';
	import {
		buildThresholdTable,
		formatMetricLabel,
		formatThresholdValue
	} from '$lib/utils/threshold-metrics';
	import SubgroupComparisonChart from '$lib/components/charts/SubgroupComparisonChart.svelte';
	import CalibrationResults from './CalibrationResults.svelte';
	import { CalibrationService, CalibrationRequestError } from '$lib/services/calibration-service';
	import MaterialSymbolsDownload from '~icons/material-symbols/download';
	import { ValidationPDFExportService, type ChartImages } from '$lib/services/validation-pdf-export-service';
	import JsonLdExportDialog from '$lib/components/validation/JsonLdExportDialog.svelte';
	import { JsonLdExportService } from '$lib/services/jsonld-export-service';
	import type { JsonLdExportOptions } from '$lib/types/jsonld-export';
	import toast from 'svelte-french-toast';

	const dispatch = createEventDispatcher<{
		close: void;
	}>();

	interface Props {
		validationJob: UiValidationJob;
		isOpen: boolean;
		model?: FullJsonLdModel;
	}

	let { validationJob, isOpen, model }: Props = $props();

	// Modal ref
	let dialogElement: HTMLDialogElement;

	// Metrics state
	let metricsData = $state<ComprehensiveMetricsResponse | null>(null);
	let isLoadingMetrics = $state(false);
	let metricsError = $state<string | null>(null);
	let metricsErrorDetails = $state<any>(null);

	// Calibration state (restored from stored validation result when available)
	let calibrationData = $state<CalibrationResponse | null>(null);
	let calibrationCsv = $state<File | null>(null);
	let calibrationColumnMetadata = $state<File | null>(null);
	let isCalibrating = $state(false);
	let calibrationError = $state<string | null>(null);
	let calibrationErrorDetails = $state<any>(null);

	// Validation error state (for failed validations)
	let validationError = $state<{
		message?: string;
		code?: string;
		technicalDetails?: string;
		userGuidance?: string;
	} | null>(null);
	let showTechnicalDetails = $state(false);

	// View mode toggles
	let showCharts = $state(true);
	let showTables = $state(true);
	let showCalibration = $state(true);

	// Export state
	let isExporting = $state(false);
	let isJsonLdDialogOpen = $state(false);

	// Chart component references for PDF export
	let radarChartRef: MetricsRadarChart;
	// Validator sends plots as base64 PNG strings; may be wrapped in a list or object
	function plotSrc(plot: unknown): string | null {
		if (!plot) return null;
		if (typeof plot === 'string') {
			if (plot.startsWith('data:image')) return plot;
			return plot.length > 100 ? `data:image/png;base64,${plot}` : null;
		}
		if (Array.isArray(plot)) {
			for (const item of plot) {
				const src = plotSrc(item);
				if (src) return src;
			}
			return null;
		}
		if (typeof plot === 'object') {
			for (const [k, v] of Object.entries(plot as Record<string, unknown>)) {
				if (k === 'error') continue;
				const src = plotSrc(v);
				if (src) return src;
			}
		}
		return null;
	}

	let rocChartRef: ROCCurveChart;
	let prChartRef: PRCurveChart;
	let reliabilityChartRef: ReliabilityDiagramChart;
	let subgroupChartRefs: Record<string, SubgroupComparisonChart> = {};
	let calibrationResultsRef: CalibrationResults | undefined;

	// Get model name for PDF
	let modelName = $derived(
		model?.['General Model Information']?.Title?.['@value'] ||
			model?.['Model name']?.['@value'] ||
			model?.title ||
			undefined
	);

	let thresholdChartRefs: Record<string, ThresholdMetricsChart> = {};

	async function exportToPDF() {
		try {
			isExporting = true;

			// Capture chart images if charts are visible
			const chartImages: ChartImages = {};

			if (showCharts) {
				// Capture radar chart
				if (radarChartRef) {
					const radarImage = radarChartRef.getImageData();
					if (radarImage) {
						chartImages.radarChart = radarImage;
					}
				}

				// Capture ROC curve
				if (rocChartRef) {
					const rocImage = rocChartRef.getImageData();
					if (rocImage) {
						chartImages.rocChart = rocImage;
					}
				}

				const thresholdImages: Record<string, string> = {};
				for (const [metric, chartRef] of Object.entries(thresholdChartRefs)) {
					const image = chartRef?.getImageData();
					if (image) thresholdImages[metric] = image;
				}
				if (Object.keys(thresholdImages).length > 0) {
					chartImages.thresholdCharts = thresholdImages;
				}

				// Capture PR curve
				if (prChartRef) {
					const prImage = prChartRef.getImageData();
					if (prImage) {
						chartImages.prChart = prImage;
					}
				}

				// Capture reliability diagram
				if (reliabilityChartRef) {
					const reliabilityImage = reliabilityChartRef.getImageData();
					if (reliabilityImage) {
						chartImages.reliabilityChart = reliabilityImage;
					}
				}

				// Capture subgroup charts
				if (Object.keys(subgroupChartRefs).length > 0) {
					chartImages.subgroupCharts = {};
					for (const [feature, chartRef] of Object.entries(subgroupChartRefs)) {
						if (chartRef) {
							const subgroupImage = chartRef.getImageData();
							if (subgroupImage) {
								chartImages.subgroupCharts[feature] = subgroupImage;
							}
						}
					}
				}

				// Capture calibration curve charts
				if (showCalibration && calibrationData && calibrationResultsRef) {
					const calibrationImages = calibrationResultsRef.getImageData();
					if (Object.keys(calibrationImages).length > 0) {
						chartImages.calibrationCharts = calibrationImages;
					}
				}
			}

			await ValidationPDFExportService.exportResultsToPDF(
				validationJob,
				metricsData,
				modelName,
				Object.keys(chartImages).length > 0 ? chartImages : undefined,
				showCalibration ? calibrationData : null
			);
			toast.success('Validation PDF exported');
		} catch (error) {
			console.error('PDF export failed:', error);
			toast.error('Failed to export PDF. Please try again.');
		} finally {
			isExporting = false;
		}
	}

	function openJsonLdExport() {
		isJsonLdDialogOpen = true;
	}

	function closeJsonLdExportDialog() {
		isJsonLdDialogOpen = false;
	}

	function exportToJsonLd(options: JsonLdExportOptions) {
		try {
			const result = JsonLdExportService.buildValidationExport(
				{
					validationJob,
					model,
					metricsData,
					calibrationData
				},
				options
			);

			JsonLdExportService.downloadJsonLd(result.document, result.fileName);
			toast.success('Validation JSON-LD exported');

			if (result.warnings.length > 0) {
				toast(`JSON-LD exported with ${result.warnings.length} warning(s).`);
				console.warn('JSON-LD export warnings:', result.warnings);
			}
		} catch (error) {
			console.error('JSON-LD export failed:', error);
			toast.error('Failed to export JSON-LD. Please try again.');
		} finally {
			closeJsonLdExportDialog();
		}
	}

	// Open/close modal based on isOpen prop
	$effect(() => {
		if (dialogElement) {
			if (isOpen) {
				dialogElement.showModal();
			} else {
				dialogElement.close();
			}
		}
	});

	// Load metrics when modal opens
	$effect(() => {
		if (isOpen && !metricsData && !isLoadingMetrics) {
			loadMetrics();
		}
	});

	async function runCalibration() {
		if (!calibrationCsv || !model) return;
		isCalibrating = true;
		calibrationError = null;
		calibrationErrorDetails = null;
		try {
			const { DatasetStepService } = await import('$lib/services/dataset-step-service');
			const modelMetadata = DatasetStepService.transformModelMetadataToFAIR(model as any);
			const result = await CalibrationService.run(modelMetadata, {
				data: calibrationCsv,
				columnMetadata: calibrationColumnMetadata ?? undefined
			} as any);

			const response = await fetch(`/api/validations/${validationJob.val_id}/calibration`, {
				method: 'PATCH',
				headers: { 'Content-Type': 'application/json' },
				body: JSON.stringify({ calibration: result })
			});
			if (!response.ok) {
				throw new Error('Calibration finished but could not be saved');
			}
			calibrationData = result;
			showCalibration = true;
			toast.success('Calibration completed');
		} catch (error: any) {
			console.error('Calibration failed:', error);
			if (error instanceof CalibrationRequestError) {
				calibrationError = error.info.message;
				calibrationErrorDetails = error.info;
			} else {
				calibrationError = error?.message || 'Calibration failed';
			}
		} finally {
			isCalibrating = false;
		}
	}

	async function loadMetrics() {
		isLoadingMetrics = true;
		metricsError = null;
		metricsErrorDetails = null;
		validationError = null;

		try {
			const storedCalibration = (validationJob.originalEvaluationData as any)?.data?.validation_result
				?.calibration;
			calibrationData = storedCalibration ?? null;

			// Debug: Log the entire validation job structure
			console.log('ResultsModal - Full validationJob:', validationJob);
			console.log('ResultsModal - originalEvaluationData:', validationJob.originalEvaluationData);

			// Check if this is a failed validation with error details
			const evalData = validationJob.originalEvaluationData as any;
			const storedError = evalData?.data?.validation_error || evalData?.validation_error;

			if (validationJob.validation_status === 'failed' && storedError) {
				console.log('Found validation error:', storedError);
				validationError = {
					message: storedError.message || 'Validation failed',
					code: storedError.code,
					technicalDetails: storedError.technicalDetails,
					userGuidance: storedError.userGuidance
				};
				isLoadingMetrics = false;
				return;
			}

			// Check multiple possible locations for comprehensive metrics

			// Try different paths where metrics might be stored
			const possibleMetrics =
				evalData?.validation_result?.comprehensive_metrics ||
				evalData?.metrics ||
				evalData?.data?.validation_result?.comprehensive_metrics ||
				evalData?.data?.metrics;

			if (possibleMetrics) {
				console.log('Found stored comprehensive metrics:', possibleMetrics);
				metricsData = possibleMetrics;
				return;
			}

			// If validation is completed but no comprehensive metrics, check for basic metrics
			if (validationJob.validation_status === 'completed' && evalData?.data?.validation_result) {
				const validationResult = evalData.data.validation_result;

				// Try to reconstruct comprehensive metrics from stored data
				if (validationResult.validation_results?.modelValidation?.details?.metrics) {
					const metrics = validationResult.validation_results.modelValidation.details.metrics;
					console.log('Reconstructing metrics from validation results:', metrics);

					// Convert to comprehensive format
					const overall: Record<string, any> = {};
					Object.entries(metrics).forEach(([key, value]) => {
						if (typeof value === 'number') {
							overall[`performance.${key}`] = value;
						} else {
							overall[key] = value;
						}
					});

					metricsData = {
						model_info: {
							name: model?.['General Model Information']?.Title?.['@value'] || 'Unknown Model',
							type: 'classification'
						},
						overall: overall,
						threshold_metrics: validationResult.threshold_metrics,
						subgroups: validationResult.subgroups
					};
					return;
				}
			}

			// Fallback: try to use Performance metric array (legacy format)
			if (evalData?.['Performance metric'] && evalData['Performance metric'].length > 0) {
				console.log('Using legacy Performance metric format');
				const perfMetrics: Record<string, any> = {};
				for (const metric of evalData['Performance metric']) {
					const label =
						metric['Metric Label']?.['rdfs:label'] || metric['Metric Label']?.['@id'] || 'Unknown';
					const value = metric['Measured metric (mean value)']?.['@value'];
					if (value !== null && value !== undefined) {
						perfMetrics[`performance.${label.toLowerCase().replace(/\s+/g, '_')}`] =
							parseFloat(value);
					}
				}

				metricsData = {
					model_info: {
						name: model?.['General Model Information']?.Title?.['@value'] || 'Unknown Model',
						type: 'classification'
					},
					overall: perfMetrics
				};
			} else {
				metricsError = 'No metrics available for this validation';
			}
		} catch (error: any) {
			console.error('Failed to load metrics:', error);
			metricsError = error.message || 'Failed to load metrics';
		} finally {
			isLoadingMetrics = false;
		}
	}

	function formatMetricValue(value: any): string {
		if (typeof value === 'number') {
			return value.toFixed(3);
		}
		if (typeof value === 'string') {
			// If it's a JSON string, try to parse and format it nicely
			try {
				const parsed = JSON.parse(value);
				return JSON.stringify(parsed, null, 2);
			} catch {
				return value;
			}
		}
		return JSON.stringify(value, null, 2);
	}

	const CI_SUFFIX = ' 95% CI';

	const METRIC_GROUPS: Record<string, string> = {
		overall_performance: 'Overall Performance',
		discrimination: 'Discrimination',
		calibration: 'Calibration',
		classification_t: 'Classification (Threshold)',
		clinical_utility: 'Clinical Utility',
		fairness: 'Fairness',
		explainability: 'Explainability'
	};

	function getMetricCategory(key: string): string {
		const dot = key.indexOf('.');
		if (dot === -1) return 'Other';
		const group = key.slice(0, dot);
		if (METRIC_GROUPS[group]) return METRIC_GROUPS[group];
		const label = group.replace(/_/g, ' ');
		return label.charAt(0).toUpperCase() + label.slice(1);
	}

	function getMetricName(key: string): string {
		const dot = key.indexOf('.');
		return dot === -1 ? key : key.slice(dot + 1);
	}

	type MetricRow = { value?: any; ci?: any };

	// Keys look like "metric_group.metric_name" with an optional " 95% CI" suffix
	function groupMetricsByCategory(
		metrics: Record<string, any>
	): Record<string, Record<string, MetricRow>> {
		const grouped: Record<string, Record<string, MetricRow>> = {};

		Object.entries(metrics).forEach(([key, value]) => {
			const category = getMetricCategory(key);
			let name = getMetricName(key);
			const isCI = name.endsWith(CI_SUFFIX);
			if (isCI) name = name.slice(0, -CI_SUFFIX.length);

			grouped[category] ??= {};
			grouped[category][name] ??= {};
			if (isCI) grouped[category][name].ci = value;
			else grouped[category][name].value = value;
		});

		const order = Object.values(METRIC_GROUPS);
		const rank = (c: string) => (order.includes(c) ? order.indexOf(c) : order.length);
		return Object.fromEntries(Object.entries(grouped).sort(([x], [y]) => rank(x) - rank(y)));
	}

	function formatCI(ci: any): string {
		if (Array.isArray(ci) && ci.length === 2 && ci.every((v) => typeof v === 'number')) {
			return `[${ci[0].toFixed(3)}, ${ci[1].toFixed(3)}]`;
		}
		return ci === undefined || ci === null ? '—' : formatMetricValue(ci);
	}

	function prepareSubgroupData(subgroups: Record<string, any>) {
		const data: Array<{ group: string; metrics: Record<string, number> }> = [];

		Object.entries(subgroups).forEach(([group, metrics]) => {
			if (typeof metrics === 'object' && metrics !== null) {
				const metricsObj = metrics as any;
				data.push({
					group,
					metrics: {
						accuracy: metricsObj['performance.accuracy'] || 0,
						precision: metricsObj['performance.precision'] || 0,
						recall: metricsObj['performance.recall'] || 0,
						f1_score: metricsObj['performance.f1_score'] || 0,
						sample_size: metricsObj.sample_size || 0
					}
				});
			}
		});

		return data;
	}

	function closeModal() {
		dispatch('close');
	}

	// Handle dialog close event (ESC key, backdrop click)
	function handleDialogClose() {
		closeModal();
	}
</script>

<dialog bind:this={dialogElement} class="modal grid-w" onclose={handleDialogClose}>
	<div class="modal-box max-w-full">
		<div class="absolute right-2 top-2 flex items-center gap-2">
			<button class="btn btn-outline btn-sm gap-2" onclick={openJsonLdExport}>
				<MaterialSymbolsDownload class="h-4 w-4" />
				Export JSON-LD
			</button>
			<button
				class="btn btn-outline btn-sm gap-2"
				onclick={exportToPDF}
				disabled={isExporting || isLoadingMetrics}
			>
				{#if isExporting}
					<span class="loading loading-spinner loading-xs"></span>
					Exporting...
				{:else}
					<MaterialSymbolsDownload class="h-4 w-4" />
					Export PDF
				{/if}
			</button>
			<form method="dialog">
				<button class="btn btn-circle btn-ghost btn-sm">✕</button>
			</form>
		</div>
		<h2 class="mb-6 text-2xl font-bold">Validation Results</h2>

		<div class="mb-4">
			<div class="grid grid-cols-3 gap-4">
				<!-- <div>
					<span class="text-base-content/70">Validation Name:</span>
					<span class="ml-2 font-medium">{validationJob.validation_name || 'Unknown'}</span>
				</div> -->
				<div>
					<span class="text-base-content/70">Created:</span>
					<span class="ml-2 font-medium">
						{new Date(validationJob.start_datetime).toLocaleString()}
					</span>
				</div>
				<div>
					<span class="text-base-content/70">Status:</span>
					<span class="ml-2 font-medium capitalize">{validationJob.validation_status}</span>
				</div>
				{#if (validationJob as any).end_datetime}
					<div>
						<span class="text-base-content/70">Completed:</span>
						<span class="ml-2 font-medium">
							{new Date((validationJob as any).end_datetime).toLocaleString()}
						</span>
					</div>
				{/if}
				<!-- View Toggle Controls -->
				<div class=" flex justify-end gap-2">
					<label class="label cursor-pointer gap-2">
						<input type="checkbox" class="toggle toggle-primary" bind:checked={showCharts} />
						<span class="label-text">Show Charts</span>
					</label>
					<label class="label cursor-pointer gap-2">
						<input type="checkbox" class="toggle toggle-primary" bind:checked={showTables} />
						<span class="label-text">Show Tables</span>
					</label>
					{#if calibrationData}
						<label class="label cursor-pointer gap-2">
							<input type="checkbox" class="toggle toggle-primary" bind:checked={showCalibration} />
							<span class="label-text">Show Calibration</span>
						</label>
					{/if}
				</div>
			</div>
		</div>

		<div class="max-h-[70vh] overflow-y-auto">
			{#if isLoadingMetrics}
				<div class="border-base-300 rounded-xl border p-6">
					<div class="flex items-center justify-center gap-4">
						<span class="loading loading-spinner loading-md"></span>
						<span class="text-base-content/70">Loading comprehensive metrics...</span>
					</div>
				</div>
			{:else if validationError}
				<!-- Display validation error with full details -->
				<div class="space-y-4">
					<div class="alert alert-error">
						<svg
							xmlns="http://www.w3.org/2000/svg"
							class="h-6 w-6 shrink-0 stroke-current"
							fill="none"
							viewBox="0 0 24 24"
						>
							<path
								stroke-linecap="round"
								stroke-linejoin="round"
								stroke-width="2"
								d="M10 14l2-2m0 0l2-2m-2 2l-2-2m2 2l2 2m7-2a9 9 0 11-18 0 9 9 0 0118 0z"
							/>
						</svg>
						<div class="flex-1">
							<h3 class="font-bold">Validation Failed</h3>
							<div class="text-sm">{validationError.message}</div>
							{#if validationError.code}
								<div class="badge badge-error badge-sm mt-1">{validationError.code}</div>
							{/if}
						</div>
					</div>

					{#if validationError.userGuidance}
						<div class="alert alert-info">
							<svg
								xmlns="http://www.w3.org/2000/svg"
								fill="none"
								viewBox="0 0 24 24"
								class="h-6 w-6 shrink-0 stroke-current"
							>
								<path
									stroke-linecap="round"
									stroke-linejoin="round"
									stroke-width="2"
									d="M13 16h-1v-4h-1m1-4h.01M21 12a9 9 0 11-18 0 9 9 0 0118 0z"
								></path>
							</svg>
							<div>
								<h4 class="font-semibold">What to do</h4>
								<p class="text-sm">{validationError.userGuidance}</p>
							</div>
						</div>
					{/if}

					{#if validationError.technicalDetails}
						<div class="border-base-300 rounded-xl border">
							<button
								class="flex w-full items-center justify-between p-4 text-left"
								onclick={() => (showTechnicalDetails = !showTechnicalDetails)}
							>
								<span class="font-semibold">Technical Details (Container Logs)</span>
								<svg
									xmlns="http://www.w3.org/2000/svg"
									class="h-5 w-5 transition-transform {showTechnicalDetails ? 'rotate-180' : ''}"
									fill="none"
									viewBox="0 0 24 24"
									stroke="currentColor"
								>
									<path
										stroke-linecap="round"
										stroke-linejoin="round"
										stroke-width="2"
										d="M19 9l-7 7-7-7"
									/>
								</svg>
							</button>
							{#if showTechnicalDetails}
								<div class="border-base-300 border-t p-4">
									<pre
										class="bg-base-200 max-h-96 overflow-auto rounded-lg p-4 text-xs">{validationError.technicalDetails}</pre>
								</div>
							{/if}
						</div>
					{/if}
				</div>
			{:else if metricsError}
				<div class="alert alert-error">
					<svg
						xmlns="http://www.w3.org/2000/svg"
						class="h-6 w-6 shrink-0 stroke-current"
						fill="none"
						viewBox="0 0 24 24"
					>
						<path
							stroke-linecap="round"
							stroke-linejoin="round"
							stroke-width="2"
							d="M10 14l2-2m0 0l2-2m-2 2l-2-2m2 2l2 2m7-2a9 9 0 11-18 0 9 9 0 0118 0z"
						/>
					</svg>
					<div>
						<h3 class="font-bold">Metrics Loading Failed</h3>
						<div class="text-sm">{metricsError}</div>
					</div>
				</div>
			{:else if metricsData}
				<!-- Parse the metrics data properly based on its structure -->
				{@const hasNestedStructure = metricsData.overall?.overall_metrics}
				{@const hasSnakeCaseKeys = metricsData.overall || metricsData.threshold_metrics}
				{@const hasCamelCaseKeys =
					metricsData['Overall Metrics'] || metricsData['Threshold Metrics']}

				<!-- Handle the nested structure where overall contains both overall_metrics and threshold_metrics -->
				{@const parsedMetrics = hasNestedStructure
					? {
							overall: metricsData.overall.overall_metrics,
							threshold_metrics: metricsData.overall.threshold_metrics,
							model_info: metricsData.model_info || { name: 'Unknown', type: 'Unknown' },
							subgroups: metricsData.subgroups
						}
					: hasCamelCaseKeys
						? {
								overall:
									typeof metricsData['Overall Metrics'] === 'string'
										? JSON.parse(metricsData['Overall Metrics'])
										: metricsData['Overall Metrics'],
								threshold_metrics:
									typeof metricsData['Threshold Metrics'] === 'string'
										? JSON.parse(metricsData['Threshold Metrics'])
										: metricsData['Threshold Metrics'],
								model_info: metricsData.model_info ||
									metricsData['Model Information'] || { name: 'Unknown', type: 'Unknown' },
								subgroups: metricsData.subgroups || metricsData['Subgroups']
							}
						: metricsData}

				<div class="grid grid-cols-1 gap-8">
					<!-- Model Information -->
					<div class="border-base-300 rounded-xl border p-6">
						<h3 class="mb-4 text-lg font-semibold">Model Information</h3>
						<div class="grid grid-cols-2 gap-4">
							<div>
								<span class="text-base-content/70">Model Name:</span>
								<span class="ml-2 font-medium">
									{parsedMetrics.model_info?.name || 'Rectum-pCR-Prediction-Clinical'}
								</span>
							</div>
							<div>
								<span class="text-base-content/70">Model Type:</span>
								<span class="ml-2 font-medium capitalize">
									{parsedMetrics.model_info?.type || 'Classification'}
								</span>
							</div>
						</div>
					</div>

					<!-- Overall Metrics -->
					{#if parsedMetrics.overall}
						{@const groupedMetrics = groupMetricsByCategory(parsedMetrics.overall)}

						<!-- Metrics Visualization Charts -->
						{#if showCharts}
							<div class="mb-6 grid grid-cols-1 gap-6 lg:grid-cols-2">
								<!-- Performance Metrics Radar Chart -->
								{#if groupedMetrics.Performance && Object.keys(groupedMetrics.Performance).length > 0}
									<div class="border-base-300 rounded-xl border p-6 lg:col-span-2">
										<MetricsRadarChart
											bind:this={radarChartRef}
											metrics={Object.fromEntries(
												Object.entries(parsedMetrics.overall).filter(([key]) =>
													key.startsWith('performance.')
												)
											)}
											title="Performance Metrics Overview"
											height={350}
										/>
									</div>
								{/if}

								<!-- ROC and PR Curves -->
								{#if parsedMetrics.threshold_metrics}
									<!-- ROC Curve -->
									{#if parsedMetrics.threshold_metrics.roc_curve?.fpr}
										<div class="border-base-300 rounded-xl border p-6">
											<ROCCurveChart
												bind:this={rocChartRef}
												fpr={parsedMetrics.threshold_metrics.roc_curve.fpr}
												tpr={parsedMetrics.threshold_metrics.roc_curve.tpr}
												auc={parsedMetrics.threshold_metrics.roc_curve.auc}
												height={350}
											/>
										</div>
									{/if}

									<!-- PR Curve -->
									{#if parsedMetrics.threshold_metrics.pr_curve?.precision}
										<div class="border-base-300 rounded-xl border p-6">
											<PRCurveChart
												bind:this={prChartRef}
												precision={parsedMetrics.threshold_metrics.pr_curve.precision}
												recall={parsedMetrics.threshold_metrics.pr_curve.recall}
												averagePrecision={parsedMetrics.threshold_metrics.pr_curve
													.average_precision}
												height={350}
											/>
										</div>
									{/if}

									<!-- Calibration Curve -->
									{#if plotSrc(parsedMetrics.threshold_metrics.calibration_curve)}
										<!-- rendered as image below -->
									{:else if parsedMetrics.threshold_metrics.calibration_curve?.confidence?.length}
										<div class="border-base-300 rounded-xl border p-6">
											<ReliabilityDiagramChart
												bind:this={reliabilityChartRef}
												confidence={parsedMetrics.threshold_metrics.calibration_curve.confidence}
												reliabilities={parsedMetrics.threshold_metrics.calibration_curve
													.reliabilities ?? []}
												binCount={parsedMetrics.threshold_metrics.calibration_curve.bin_count ?? []}
												height={350}
											/>
										</div>
									{:else if parsedMetrics.threshold_metrics.calibration_curve?.error}
										<div class="border-base-300 rounded-xl border p-6">
											<h4 class="mb-2 text-base font-semibold">Calibration Curve</h4>
											<p class="text-base-content/70 text-sm">
												{parsedMetrics.threshold_metrics.calibration_curve.error}
											</p>
										</div>
									{/if}
									{#each [{ key: 'calibration_curve', title: 'Calibration Curve (Reliability Diagram)' }, { key: 'violin_data', title: 'Predicted Probability Distribution (Violin Plot)' }] as plot}
										{@const src = plotSrc(parsedMetrics.threshold_metrics[plot.key])}
										{#if src}
											<div class="border-base-300 rounded-xl border p-6">
												<h4 class="mb-3 text-base font-semibold">{plot.title}</h4>
												<img {src} alt={plot.title} class="mx-auto h-auto max-w-full" />
											</div>
										{/if}
									{/each}
								{/if}
							</div>
						{/if}

						<!-- Metrics Tables -->
						{#if showTables && Object.keys(groupedMetrics).length > 0}
							{#each Object.entries(groupedMetrics) as [category, metrics]}
								<div class="border-base-300 rounded-xl border p-6">
									<h3 class="mb-4 text-lg font-semibold">{category} Metrics</h3>
									<div class="overflow-x-auto">
										<table class="table-zebra table w-full">
											<thead>
												<tr>
													<th>Metric</th>
													<th>Value</th>
													<th>95% CI</th>
												</tr>
											</thead>
											<tbody>
												{#each Object.entries(metrics) as [name, row]}
													<tr>
														<td class="font-medium capitalize">{name.replace(/_/g, ' ')}</td>
														<td class="font-mono">
															{row.value === undefined ? '—' : formatMetricValue(row.value)}
														</td>
														<td class="font-mono">{formatCI(row.ci)}</td>
													</tr>
												{/each}
											</tbody>
										</table>
									</div>
								</div>
							{/each}
						{/if}
					{/if}

					<!-- Threshold Analysis (for classification models) -->
					{#if parsedMetrics.threshold_metrics}
						{@const thresholdData = parsedMetrics.threshold_metrics}
						<div class="border-base-300 rounded-xl border p-6">
							<h3 class="mb-4 text-lg font-semibold">Threshold Analysis</h3>

							{#if thresholdData.probability_preprocessing}
								<div class="alert alert-info mb-4">
									<svg
										xmlns="http://www.w3.org/2000/svg"
										fill="none"
										viewBox="0 0 24 24"
										class="h-6 w-6 shrink-0 stroke-current"
									>
										<path
											stroke-linecap="round"
											stroke-linejoin="round"
											stroke-width="2"
											d="M13 16h-1v-4h-1m1-4h.01M21 12a9 9 0 11-18 0 9 9 0 0118 0z"
										></path>
									</svg>
									<span class="text-sm">{thresholdData.probability_preprocessing}</span>
								</div>
							{/if}

							<div class="grid grid-cols-1 gap-6 lg:grid-cols-2">
								<!-- ROC Curve Info -->
								{#if typeof thresholdData.roc_curve?.auc === 'number'}
									<div class="card bg-base-200">
										<div class="card-body">
											<h4 class="card-title text-base">ROC Curve</h4>
											<div class="stats stats-vertical">
												<div class="stat">
													<div class="stat-title">AUC Score</div>
													<div class="stat-value text-2xl">
														{thresholdData.roc_curve.auc.toFixed(3)}
													</div>
												</div>
											</div>
										</div>
									</div>
								{/if}

								<!-- Precision-Recall Curve Info -->
								{#if typeof thresholdData.pr_curve?.average_precision === 'number'}
									<div class="card bg-base-200">
										<div class="card-body">
											<h4 class="card-title text-base">Precision-Recall Curve</h4>
											<div class="stats stats-vertical">
												<div class="stat">
													<div class="stat-title">Average Precision</div>
													<div class="stat-value text-2xl">
														{thresholdData.pr_curve.average_precision.toFixed(3)}
													</div>
												</div>
											</div>
										</div>
									</div>
								{/if}
							</div>

							{#if thresholdData.error || thresholdData.status === 'error'}
								<div class="alert alert-warning mt-4">
									<span class="text-sm">
										{thresholdData.error || thresholdData.message || 'Threshold analysis failed'}
									</span>
								</div>
							{/if}

							{#if thresholdData.threshold_metrics}
								{@const table = buildThresholdTable(thresholdData.threshold_metrics)}
								{@const rows = table.rows}
								{@const columns = [...table.scalarKeys, ...table.nestedKeys]}
								{#if showCharts}
									<div class="mt-6 grid grid-cols-1 gap-6 lg:grid-cols-2">
										{#each table.scalarKeys as key, i (key)}
											<div class="border-base-300 rounded-xl border p-6">
												<ThresholdMetricsChart
													bind:this={thresholdChartRefs[key]}
													thresholds={rows.map((r) => r.threshold)}
													series={{ [formatMetricLabel(key)]: rows.map((r) => r.values[key] ?? null) }}
													colorIndex={i}
													title={formatMetricLabel(key)}
													height={350}
												/>
											</div>
										{/each}
									</div>
								{/if}

								{#if showTables}
									<div class="mt-6">
										<h4 class="mb-3 text-base font-semibold">Threshold Performance</h4>
										<div class="max-h-96 overflow-auto">
											<table class="table-compact table-pin-rows table w-full">
												<thead>
													<tr>
														<th>Threshold</th>
														{#each columns as col}
															<th>{formatMetricLabel(col)}</th>
														{/each}
													</tr>
												</thead>
												<tbody>
													{#each rows as { threshold, values }}
														<tr>
															<td class="font-mono">{threshold.toFixed(2)}</td>
															{#each columns as col}
																<td class="font-mono">{formatThresholdValue(values[col])}</td>
															{/each}
														</tr>
													{/each}
												</tbody>
											</table>
										</div>
									</div>
								{/if}
							{/if}
						</div>
					{/if}

					<!-- Subgroup Analysis -->
					{#if parsedMetrics.subgroups && Object.keys(parsedMetrics.subgroups).length > 0}
						<div class="border-base-300 rounded-xl border p-6">
							<h3 class="mb-4 text-lg font-semibold">Subgroup Analysis</h3>
							{#each Object.entries(parsedMetrics.subgroups) as [feature, subgroups]}
								<div class="mb-6">
									<h4 class="mb-3 text-base font-semibold capitalize">
										{feature.replace(/_/g, ' ')}
									</h4>
									{#if typeof subgroups === 'object' && subgroups !== null}
										{@const subgroupData = prepareSubgroupData(subgroups)}

										{#if showCharts && subgroupData.length > 0}
											<div class="mb-4">
												<SubgroupComparisonChart
													bind:this={subgroupChartRefs[feature]}
													{subgroupData}
													selectedMetric="accuracy"
													title={`${feature.replace(/_/g, ' ')} - Performance Comparison`}
													height={300}
												/>
											</div>
										{/if}

										{#if showTables}
											<div class="overflow-x-auto">
												<table class="table-compact table w-full">
													<thead>
														<tr>
															<th>Subgroup</th>
															<th>Sample Size</th>
															<th>Accuracy</th>
															<th>Precision</th>
															<th>Recall</th>
														</tr>
													</thead>
													<tbody>
														{#each Object.entries(subgroups) as [subgroup, metrics]}
															{#if typeof metrics === 'object' && metrics !== null}
																{@const metricsObj = metrics as any}
																<tr>
																	<td class="font-medium">{subgroup}</td>
																	<td>{metricsObj.sample_size || 'N/A'}</td>
																	<td class="font-mono">
																		{metricsObj['performance.accuracy']?.toFixed(3) || 'N/A'}
																	</td>
																	<td class="font-mono">
																		{metricsObj['performance.precision']?.toFixed(3) || 'N/A'}
																	</td>
																	<td class="font-mono">
																		{metricsObj['performance.recall']?.toFixed(3) || 'N/A'}
																	</td>
																</tr>
															{/if}
														{/each}
													</tbody>
												</table>
											</div>
										{/if}
									{/if}
								</div>
							{/each}
						</div>
					{/if}

					<!-- Run calibration (closed testing procedure) -->
					{#if validationJob.validation_status === 'completed'}
						<div class="border-base-300 rounded-xl border p-6">
							<h3 class="mb-2 text-lg font-semibold">Model update (calibration)</h3>
							<p class="text-base-content/70 mb-4 text-sm">
								Review the validation results above, then decide whether to run the closed testing
								procedure. Select the dataset used for validation to run calibration.
							</p>
							<div class="flex flex-wrap items-end gap-4">
								<label class="form-control">
									<span class="label-text mb-1 text-sm">Dataset (CSV)</span>
									<input
										type="file"
										accept=".csv"
										class="file-input file-input-bordered file-input-sm"
										disabled={isCalibrating}
										onchange={(e) => (calibrationCsv = e.currentTarget.files?.[0] ?? null)}
									/>
								</label>
								<label class="form-control">
									<span class="label-text mb-1 text-sm">Column metadata (JSON, optional)</span>
									<input
										type="file"
										accept=".json"
										class="file-input file-input-bordered file-input-sm"
										disabled={isCalibrating}
										onchange={(e) => (calibrationColumnMetadata = e.currentTarget.files?.[0] ?? null)}
									/>
								</label>
								<button
									class="btn btn-primary btn-sm"
									onclick={runCalibration}
									disabled={isCalibrating || !calibrationCsv || !model}
								>
									{#if isCalibrating}
										<span class="loading loading-spinner loading-sm"></span>
										Calibrating...
									{:else}
										{calibrationData ? 'Re-run calibration' : 'Run calibration'}
									{/if}
								</button>
							</div>
							{#if calibrationError}
								<div class="alert alert-error mt-4">
									<div>
										<h4 class="font-bold">Calibration failed</h4>
										<div class="text-sm">{calibrationError}</div>
										{#if calibrationErrorDetails?.userGuidance}
											<div class="mt-2 text-sm">{calibrationErrorDetails.userGuidance}</div>
										{/if}
										{#if calibrationErrorDetails?.technicalDetails}
											<details class="mt-2">
												<summary class="cursor-pointer text-sm">Technical details</summary>
												<pre class="text-xs whitespace-pre-wrap">{calibrationErrorDetails.technicalDetails}</pre>
											</details>
										{/if}
									</div>
								</div>
							{/if}
						</div>
					{/if}

					<!-- Calibration -->
					{#if calibrationData && showCalibration}
						<div class="border-base-300 rounded-xl border p-6">
							<h3 class="mb-4 text-lg font-semibold">Calibration</h3>
							<CalibrationResults bind:this={calibrationResultsRef} calibration={calibrationData} />
						</div>
					{/if}

					<!-- Display any other metrics that don't fit the standard categories -->
					{#if metricsData}
						{@const displayedKeys = [
							'model_info',
							'overall',
							'threshold_metrics',
							'subgroups',
							'Overall Metrics',
							'Threshold Metrics'
						]}
						{@const otherMetrics = Object.entries(metricsData).filter(
							([key]) => !displayedKeys.includes(key)
						)}
						{#if otherMetrics.length > 0}
							<div class="border-base-300 rounded-xl border p-6">
								<h3 class="mb-4 text-lg font-semibold">Other Metrics</h3>
								<div class="overflow-x-auto">
									<table class="table-zebra table w-full">
										<thead>
											<tr>
												<th>Metric</th>
												<th>Value</th>
											</tr>
										</thead>
										<tbody>
											{#each otherMetrics as [key, value]}
												<tr>
													<td class="font-medium">{key}</td>
													<td class="font-mono text-sm">{formatMetricValue(value)}</td>
												</tr>
											{/each}
										</tbody>
									</table>
								</div>
							</div>
						{/if}
					{/if}
				</div>
			{:else}
				<!-- Fallback display for validations without comprehensive metrics -->
				<div class="border-base-300 rounded-xl border p-6">
					<h3 class="mb-4 text-lg font-semibold">Basic Validation Information</h3>
					<div class="grid grid-cols-1 gap-4">
						<div>
							<span class="text-base-content/70">Data Provided:</span>
							<span class="ml-2 font-medium">{validationJob.dataProvided ? 'Yes' : 'No'}</span>
						</div>
						<div>
							<span class="text-base-content/70">Data Characteristics:</span>
							<span class="ml-2 font-medium">
								{validationJob.dataCharacteristics ? 'Yes' : 'No'}
							</span>
						</div>
						<div>
							<span class="text-base-content/70">Metrics Available:</span>
							<span class="ml-2 font-medium">{validationJob.metrics ? 'Yes' : 'No'}</span>
						</div>
					</div>

					{#if validationJob.originalEvaluationData?.['Performance metric']}
						<div class="mt-6">
							<h4 class="mb-3 text-base font-semibold">Performance Metrics</h4>
							<div class="overflow-x-auto">
								<table class="table-zebra table w-full">
									<thead>
										<tr>
											<th>Metric</th>
											<th>Value</th>
										</tr>
									</thead>
									<tbody>
										{#each validationJob.originalEvaluationData['Performance metric'] as metric}
											{@const label =
												metric['Metric Label']?.['rdfs:label'] ||
												metric['Metric Label']?.['@id'] ||
												'Unknown Metric'}
											{@const value = metric['Measured metric (mean value)']?.['@value']}
											<tr>
												<td class="font-medium">{label}</td>
												<td class="font-mono">
													{value !== null && value !== undefined
														? parseFloat(value).toFixed(3)
														: 'N/A'}
												</td>
											</tr>
										{/each}
									</tbody>
								</table>
							</div>
						</div>
					{/if}

					<div class="alert alert-info mt-6">
						<svg
							xmlns="http://www.w3.org/2000/svg"
							fill="none"
							viewBox="0 0 24 24"
							class="h-6 w-6 shrink-0 stroke-current"
						>
							<path
								stroke-linecap="round"
								stroke-linejoin="round"
								stroke-width="2"
								d="M13 16h-1v-4h-1m1-4h.01M21 12a9 9 0 11-18 0 9 9 0 0118 0z"
							></path>
						</svg>
						<span class="text-sm">
							This validation was created before comprehensive metrics were implemented. Only basic
							information is available.
						</span>
					</div>
				</div>
			{/if}
		</div>

		<div class="modal-action mt-8">
			<form method="dialog">
				<button class="btn btn-primary">Close</button>
			</form>
		</div>
	</div>
	<form method="dialog" class="modal-backdrop">
		<button>close</button>
	</form>
</dialog>

<JsonLdExportDialog
	isOpen={isJsonLdDialogOpen}
	availableSections={['validationResults', 'combined']}
	defaultSection="validationResults"
	title="Export Validation JSON-LD"
	on:confirm={(event) => exportToJsonLd(event.detail)}
	on:cancel={closeJsonLdExportDialog}
/>
