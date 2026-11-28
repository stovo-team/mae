# Data Models & Entities

<!-- okf:generated:start -->
Distilled domain structures, entities, and database model contracts.

```mermaid
erDiagram
  ProjectInventory {
    String project_name
    String version
    BTreeMap_String,_String_ dependencies
    BTreeMap_String,_String_ dev_dependencies
    Vec_String_ entry_files
    Vec_String_ tsx_files
  }
  ReactSourceAdapter {
    TargetPlatform target_platform
    Mutex_Option_String__ last_source_path
  }
  ScreenshotObservation {
    String name
    String file_path
    u32 viewport_width
    u32 viewport_height
    String route_path
  }
  RouteTransitionObservation {
    String from_route
    String to_route
    String trigger_event
    u64 duration_ms
  }
  DomAccessibilityObservation {
    String component_id
    String role
    String accessible_name
    (f64,_f64,_f64,_f64) bounding_box
  }
  RuntimeTraceBaseline {
    String manifest_id
    ArtifactRevision source_revision
    u32 viewport_width
    u32 viewport_height
    Vec_ScreenshotObservation_ screenshots
    Vec_RouteTransitionObservation_ route_transitions
  }
  TestDir {
    PathBuf path
  }
  LeadRecord {
    String id
    String email
    String domain
    String company
    String role
  }
  DomainProfile {
    String domain
    String employee_band
    String enrichment_hash
    i64 lead_score
    String tier
  }
  PipelineStateLedger {
    i64 cache_hits
    Vec_String_ completed_ids
    BTreeMap_String,_DomainProfile_ domain_cache
    Vec_JsonValue_ enriched_leads
    Vec_String_ failed_ids
    i64 resumed_skipped
  }
  CliArgs {
    bool verbose
    bool quiet
    Subcommand subcommand
  }
  RustCliTargetAdapter {
    Mutex_u64_ revision_counter
  }
  CrunchSummary {
    String command
    String mode
    usize workers
    usize total_records
    usize total_work_units
    f64 composite_mean
  }
  CliArgs {
    bool verbose
    bool quiet
    Subcommand subcommand
  }
  TempDir {
    PathBuf path
  }
  RustSlintAdapterConfig {
    String crate_name
    String window_title
    u32 window_width
    u32 window_height
    WorkspaceTopology topology
  }
  RustSlintTargetAdapter {
    RustSlintAdapterConfig config
  }
  AppearanceSettings {
    String brand
    String theme_mode
    f32 bubble_radius_px
    f32 control_radius_px
    f32 spacing_px
    f32 icon_size_px
  }
  AppState {
    String,_pub_search:_String,_pub_tasks:_Vec_String_,_pub_loading:_bool current_route
  }
  AppState {
    bool initialized
    String current_route
    bool loading
    Option_String_ error_message
    Vec_String_ items
    Vec_String_ completed_items
  }
  CheckpointSnapshot {
    MigrationId migration_id
    Option_PlanHash_ plan_hash
    ArtifactRevision current_target_revision
    Vec_(TaskId,_TaskState,_u32)_ task_states
    Vec_TaskId_ accepted_tasks
  }
  ReproducibilityGate {
    String mae_commit_sha
    String rustc_version
    String python_version
    BTreeMap_String,_ContentHash_ fixture_hashes
  }
  AgentContainmentPolicy {
    PathBuf working_dir
    Vec_PathBuf_ read_only_fixtures
    bool network_disabled
    Duration timeout
    usize max_output_bytes
  }
  SubprocessRunnerConfig {
    String executable
    Vec_String_ base_args
    AgentContainmentPolicy containment
  }
  CodexAgentBackend {
    Option_SubprocessRunnerConfig_ runner
  }
```

## Model Catalog

### `ProjectInventory`
_Source: `crates/mae-adapter-react/src/discovery.rs`_

| Field | Type |
| :--- | :--- |
| `project_name` | `String` |
| `version` | `String` |
| `dependencies` | `BTreeMap<String, String>` |
| `dev_dependencies` | `BTreeMap<String, String>` |
| `entry_files` | `Vec<String>` |
| `tsx_files` | `Vec<String>` |
| `ts_files` | `Vec<String>` |
| `style_files` | `Vec<String>` |
| `asset_files` | `Vec<String>` |
| `module_dependencies` | `Vec<(String, String)>` |
| `has_tsconfig` | `bool` |

### `ReactSourceAdapter`
_Source: `crates/mae-adapter-react/src/lib.rs`_

| Field | Type |
| :--- | :--- |
| `target_platform` | `TargetPlatform` |
| `last_source_path` | `Mutex<Option<String>>` |

### `ScreenshotObservation`
_Source: `crates/mae-adapter-react/src/runtime_capture.rs`_

| Field | Type |
| :--- | :--- |
| `name` | `String` |
| `file_path` | `String` |
| `viewport_width` | `u32` |
| `viewport_height` | `u32` |
| `route_path` | `String` |

### `RouteTransitionObservation`
_Source: `crates/mae-adapter-react/src/runtime_capture.rs`_

| Field | Type |
| :--- | :--- |
| `from_route` | `String` |
| `to_route` | `String` |
| `trigger_event` | `String` |
| `duration_ms` | `u64` |

### `DomAccessibilityObservation`
_Source: `crates/mae-adapter-react/src/runtime_capture.rs`_

| Field | Type |
| :--- | :--- |
| `component_id` | `String` |
| `role` | `String` |
| `accessible_name` | `String` |
| `bounding_box` | `(f64, f64, f64, f64)` |

### `RuntimeTraceBaseline`
_Source: `crates/mae-adapter-react/src/runtime_capture.rs`_

| Field | Type |
| :--- | :--- |
| `manifest_id` | `String` |
| `source_revision` | `ArtifactRevision` |
| `viewport_width` | `u32` |
| `viewport_height` | `u32` |
| `screenshots` | `Vec<ScreenshotObservation>` |
| `route_transitions` | `Vec<RouteTransitionObservation>` |
| `dom_observations` | `Vec<DomAccessibilityObservation>` |

### `TestDir`
_Source: `crates/mae-adapter-react/tests/seam3_react_adapter_tests.rs`_

| Field | Type |
| :--- | :--- |
| `path` | `PathBuf` |

### `LeadRecord`
_Source: `crates/mae-adapter-rust-cli/src/lead_enrich_templates.rs`_

| Field | Type |
| :--- | :--- |
| `id` | `String` |
| `email` | `String` |
| `domain` | `String` |
| `company` | `String` |
| `role` | `String` |

### `DomainProfile`
_Source: `crates/mae-adapter-rust-cli/src/lead_enrich_templates.rs`_

| Field | Type |
| :--- | :--- |
| `domain` | `String` |
| `employee_band` | `String` |
| `enrichment_hash` | `String` |
| `lead_score` | `i64` |
| `tier` | `String` |

### `PipelineStateLedger`
_Source: `crates/mae-adapter-rust-cli/src/lead_enrich_templates.rs`_

| Field | Type |
| :--- | :--- |
| `cache_hits` | `i64` |
| `completed_ids` | `Vec<String>` |
| `domain_cache` | `BTreeMap<String, DomainProfile>` |
| `enriched_leads` | `Vec<JsonValue>` |
| `failed_ids` | `Vec<String>` |
| `resumed_skipped` | `i64` |
| `retried_count` | `i64` |
| `stage_status` | `String` |

### `CliArgs`
_Source: `crates/mae-adapter-rust-cli/src/lead_enrich_templates.rs`_

| Field | Type |
| :--- | :--- |
| `verbose` | `bool` |
| `quiet` | `bool` |
| `subcommand` | `Subcommand` |

### `RustCliTargetAdapter`
_Source: `crates/mae-adapter-rust-cli/src/lib.rs`_

| Field | Type |
| :--- | :--- |
| `revision_counter` | `Mutex<u64>` |

### `CrunchSummary`
_Source: `crates/mae-adapter-rust-cli/src/lib.rs`_

| Field | Type |
| :--- | :--- |
| `command` | `String` |
| `mode` | `String` |
| `workers` | `usize` |
| `total_records` | `usize` |
| `total_work_units` | `usize` |
| `composite_mean` | `f64` |
| `aggregate_checksum` | `String` |

### `CliArgs`
_Source: `crates/mae-adapter-rust-cli/src/lib.rs`_

| Field | Type |
| :--- | :--- |
| `verbose` | `bool` |
| `quiet` | `bool` |
| `subcommand` | `Subcommand` |

### `TempDir`
_Source: `crates/mae-adapter-rust-cli/tests/seam_rust_cli_adapter_tests.rs`_

| Field | Type |
| :--- | :--- |
| `path` | `PathBuf` |

### `RustSlintAdapterConfig`
_Source: `crates/mae-adapter-rust-slint/src/codegen.rs`_

| Field | Type |
| :--- | :--- |
| `crate_name` | `String` |
| `window_title` | `String` |
| `window_width` | `u32` |
| `window_height` | `u32` |
| `topology` | `WorkspaceTopology` |

### `RustSlintTargetAdapter`
_Source: `crates/mae-adapter-rust-slint/src/codegen.rs`_

| Field | Type |
| :--- | :--- |
| `config` | `RustSlintAdapterConfig` |

### `AppearanceSettings`
_Source: `crates/mae-adapter-rust-slint/src/codegen.rs`_

| Field | Type |
| :--- | :--- |
| `brand` | `String` |
| `theme_mode` | `String` |
| `bubble_radius_px` | `f32` |
| `control_radius_px` | `f32` |
| `spacing_px` | `f32` |
| `icon_size_px` | `f32` |
| `font_size_px` | `f32` |
| `motion_scale` | `f32` |
| `motion_duration_ms` | `f32` |
| `primary_color` | `String` |
| `secondary_color` | `String` |
| `surface_color` | `String` |
| `strings_locale` | `String` |
| `app_title_en` | `String` |
| `app_title_ru` | `String` |
| `chat_empty_en` | `String` |
| `chat_empty_ru` | `String` |

### `AppState`
_Source: `crates/mae-adapter-rust-slint/src/codegen.rs`_

| Field | Type |
| :--- | :--- |
| `current_route` | `String, pub search: String, pub tasks: Vec<String>, pub loading: bool` |

### `AppState`
_Source: `crates/mae-adapter-rust-slint/src/codegen.rs`_

| Field | Type |
| :--- | :--- |
| `initialized` | `bool` |
| `current_route` | `String` |
| `loading` | `bool` |
| `error_message` | `Option<String>` |
| `items` | `Vec<String>` |
| `completed_items` | `Vec<String>` |
| `filter_query` | `String` |
| `wip_limit` | `u32` |
| `notifications_muted` | `bool` |
| `compact_mode` | `bool` |
| `time_range` | `String` |
| `theme_mode` | `String` |
| `task_priority` | `String` |
| `sort_order` | `String` |
| `responsive_columns` | `u32` |
| `card_columns` | `BTreeMap<String, String>` |
| `custom_fields` | `BTreeMap<String, String>` |

### `CheckpointSnapshot`
_Source: `crates/mae-application/src/aamf_runtime.rs`_

| Field | Type |
| :--- | :--- |
| `migration_id` | `MigrationId` |
| `plan_hash` | `Option<PlanHash>` |
| `current_target_revision` | `ArtifactRevision` |
| `task_states` | `Vec<(TaskId, TaskState, u32)>` |
| `accepted_tasks` | `Vec<TaskId>` |

### `ReproducibilityGate`
_Source: `crates/mae-application/src/aamf_runtime.rs`_

| Field | Type |
| :--- | :--- |
| `mae_commit_sha` | `String` |
| `rustc_version` | `String` |
| `python_version` | `String` |
| `fixture_hashes` | `BTreeMap<String, ContentHash>` |

### `AgentContainmentPolicy`
_Source: `crates/mae-application/src/aamf_runtime.rs`_

| Field | Type |
| :--- | :--- |
| `working_dir` | `PathBuf` |
| `read_only_fixtures` | `Vec<PathBuf>` |
| `network_disabled` | `bool` |
| `timeout` | `Duration` |
| `max_output_bytes` | `usize` |

### `SubprocessRunnerConfig`
_Source: `crates/mae-application/src/aamf_runtime.rs`_

| Field | Type |
| :--- | :--- |
| `executable` | `String` |
| `base_args` | `Vec<String>` |
| `containment` | `AgentContainmentPolicy` |

### `CodexAgentBackend`
_Source: `crates/mae-application/src/aamf_runtime.rs`_

| Field | Type |
| :--- | :--- |
| `runner` | `Option<SubprocessRunnerConfig>` |

### `ClaudeCodeAgentBackend`
_Source: `crates/mae-application/src/aamf_runtime.rs`_

| Field | Type |
| :--- | :--- |
| `runner` | `Option<SubprocessRunnerConfig>` |

### `CopilotAgentBackend`
_Source: `crates/mae-application/src/aamf_runtime.rs`_

| Field | Type |
| :--- | :--- |
| `runner` | `Option<SubprocessRunnerConfig>` |

### `DeterministicMockAgentBackend`
_Source: `crates/mae-application/src/aamf_runtime.rs`_

| Field | Type |
| :--- | :--- |
| `custom_responses` | `BTreeMap<String, AgentResult>` |
| `default_success` | `bool` |

### `InMemoryArtifactRepository`
_Source: `crates/mae-application/src/artifact_store.rs`_

| Field | Type |
| :--- | :--- |
| `artifacts` | `BTreeMap<(ArtifactId, ArtifactRevision), VersionedArtifact>` |

### `FileSystemArtifactRepository`
_Source: `crates/mae-application/src/artifact_store.rs`_

| Field | Type |
| :--- | :--- |
| `base_dir` | `PathBuf` |

### `OkfKnowledgeRepository`
_Source: `crates/mae-application/src/okf.rs`_

| Field | Type |
| :--- | :--- |
| `root_path` | `PathBuf` |

### `OpfPrompt`
_Source: `crates/mae-application/src/opf.rs`_

| Field | Type |
| :--- | :--- |
| `id` | `String` |
| `format` | `String` |
| `description` | `String` |
| `tags` | `Vec<String>` |
| `required_inputs` | `Vec<String>` |
| `optional_inputs` | `Vec<String>` |
| `template` | `String` |

### `OpfPromptProvider`
_Source: `crates/mae-application/src/opf.rs`_

| Field | Type |
| :--- | :--- |
| `prompts` | `BTreeMap<String, OpfPrompt>` |

### `LegacyPromptProvider`
_Source: `crates/mae-application/src/opf.rs`_

| Field | Type |
| :--- | :--- |
| `templates` | `BTreeMap<String, String>` |

### `MigrationRunReport`
_Source: `crates/mae-application/src/orchestrator.rs`_

| Field | Type |
| :--- | :--- |
| `migration_id` | `MigrationId` |
| `plan_hash` | `Option<PlanHash>` |
| `final_target_revision` | `ArtifactRevision` |
| `health_score` | `HealthScore` |
| `completion_status` | `Result<(), Vec<String>>` |
| `task_states` | `Vec<(TaskId, TaskState)>` |
| `total_evidence_count` | `usize` |
| `waves_executed` | `usize` |
| `repairs_triggered` | `u32` |
| `checkpoint_saved` | `bool` |
| `eval_metrics` | `MigrationEvalMetrics` |

### `MigrationOrchestrator`
_Source: `crates/mae-application/src/orchestrator.rs`_

| Field | Type |
| :--- | :--- |
| `prompt_provider` | `Box<dyn PromptProviderPort>` |
| `knowledge_repo` | `Box<dyn KnowledgeRepositoryPort>` |
| `agent_backend` | `Box<dyn AgentBackendPort>` |
| `source_adapter` | `Box<dyn SourceAdapterPort>` |
| `target_adapter` | `Box<dyn TargetAdapterPort>` |
| `artifact_repo` | `Box<dyn ArtifactRepositoryPort>` |
| `verifiers` | `Vec<Box<dyn VerifierPluginPort>>` |
| `checkpoint_path` | `Option<PathBuf>` |
| `execution_mode` | `ExecutionMode` |

### `AlwaysPassVerifier`
_Source: `crates/mae-application/tests/seam2_application_tests.rs`_

| Field | Type |
| :--- | :--- |
| `category` | `VerificationCategory` |

### `FlakyThenPassVerifier`
_Source: `crates/mae-application/tests/seam2_application_tests.rs`_

| Field | Type |
| :--- | :--- |
| `category` | `VerificationCategory` |
| `attempt` | `AtomicU32` |

### `MvpPipelineConfig`
_Source: `crates/mae-cli/src/lib.rs`_

| Field | Type |
| :--- | :--- |
| `repo_root` | `PathBuf` |
| `source_dir` | `PathBuf` |
| `target_dir` | `PathBuf` |
| `artifacts_dir` | `PathBuf` |
| `checkpoint_path` | `Option<PathBuf>` |
| `target_crate_name` | `String` |
| `target_platform` | `TargetPlatform` |
| `execute_cargo_test_on_target` | `bool` |

### `MvpPipelineOutcome`
_Source: `crates/mae-cli/src/lib.rs`_

| Field | Type |
| :--- | :--- |
| `run_report` | `MigrationRunReport` |
| `capability_report` | `CapabilityReport` |
| `semantic_model` | `SemanticUiModel` |
| `runtime_baseline` | `Option<RuntimeTraceBaseline>` |
| `aggregate` | `MigrationAggregate` |

### `FlakyFirstAttemptBehavioralVerifier`
_Source: `crates/mae-cli/tests/seam5_e2e_mvp_tests.rs`_

| Field | Type |
| :--- | :--- |
| `calls` | `Arc<Mutex<u32>>` |

### `MigrationAggregate`
_Source: `crates/mae-domain/src/aggregate.rs`_

| Field | Type |
| :--- | :--- |
| `id` | `MigrationId` |
| `source_fingerprint` | `String` |
| `contracts` | `BTreeMap<ContractId, Contract>` |
| `tasks` | `BTreeMap<TaskId, MigrationTask>` |
| `capability_report` | `CapabilityReport` |
| `plan_hash` | `Option<PlanHash>` |
| `current_target_revision` | `ArtifactRevision` |
| `evidence_ledger` | `Vec<EvidenceRecord>` |
| `uncommitted_events` | `Vec<DomainEvent>` |

### `ArtifactProvenance`
_Source: `crates/mae-domain/src/artifact.rs`_

| Field | Type |
| :--- | :--- |
| `origin` | `ProvenanceOrigin` |
| `generator_id` | `String` |
| `timestamp_iso` | `String` |
| `source_revision` | `ArtifactRevision` |

### `VersionedArtifact`
_Source: `crates/mae-domain/src/artifact.rs`_

| Field | Type |
| :--- | :--- |
| `id` | `ArtifactId` |
| `kind` | `ArtifactKind` |
| `revision` | `ArtifactRevision` |
| `content_hash` | `ContentHash` |
| `provenance` | `ArtifactProvenance` |
| `content` | `Vec<u8>` |

### `MigrationGap`
_Source: `crates/mae-domain/src/capability.rs`_

| Field | Type |
| :--- | :--- |
| `source_location` | `String` |
| `affected_contracts` | `Vec<ContractId>` |
| `severity` | `ContractSeverity` |
| `strategy` | `MigrationStrategy` |
| `reason_code` | `GapReasonCode` |
| `human_decision_required` | `bool` |
| `description` | `String` |

### `CapabilityAssessment`
_Source: `crates/mae-domain/src/capability.rs`_

| Field | Type |
| :--- | :--- |
| `feature_name` | `String` |
| `level` | `CapabilityLevel` |
| `strategy` | `MigrationStrategy` |
| `gaps` | `Vec<MigrationGap>` |
| `notes` | `String` |

### `CapabilityReport`
_Source: `crates/mae-domain/src/capability.rs`_

| Field | Type |
| :--- | :--- |
| `assessments` | `Vec<CapabilityAssessment>` |
| `gaps` | `Vec<MigrationGap>` |

### `ContractStimulus`
_Source: `crates/mae-domain/src/contract.rs`_

| Field | Type |
| :--- | :--- |
| `action_type` | `String` |
| `payload` | `String` |

### `ObservableExpectation`
_Source: `crates/mae-domain/src/contract.rs`_

| Field | Type |
| :--- | :--- |
| `key` | `String` |
| `expected_value` | `String` |

### `Contract`
_Source: `crates/mae-domain/src/contract.rs`_

| Field | Type |
| :--- | :--- |
| `id` | `ContractId` |
| `name` | `String` |
| `description` | `String` |
| `category` | `VerificationCategory` |
| `severity` | `ContractSeverity` |
| `preconditions` | `Vec<String>` |
| `stimulus` | `Option<ContractStimulus>` |
| `expectations` | `Vec<ObservableExpectation>` |
| `tolerance` | `TolerancePolicy` |

### `HealthScore`
_Source: `crates/mae-domain/src/policies.rs`_

| Field | Type |
| :--- | :--- |
| `progress` | `f64` |
| `correctness_gate` | `u32` |
| `score` | `f64` |

### `PromptSource`
_Source: `crates/mae-domain/src/ports.rs`_

| Field | Type |
| :--- | :--- |
| `id` | `String` |
| `name` | `String` |
| `template` | `String` |
| `variables` | `Vec<String>` |

### `PromptProvenance`
_Source: `crates/mae-domain/src/ports.rs`_

| Field | Type |
| :--- | :--- |
| `prompt_id` | `String` |
| `content_digest` | `String` |
| `rendered_vars` | `Vec<(String, String)>` |

### `ScenarioInvocation`
_Source: `crates/mae-domain/src/ports.rs`_

| Field | Type |
| :--- | :--- |
| `scenario_id` | `String` |
| `contract_id` | `ContractId` |
| `input_actions` | `Vec<String>` |
| `timeout_ms` | `u64` |

### `AgentResult`
_Source: `crates/mae-domain/src/ports.rs`_

| Field | Type |
| :--- | :--- |
| `output_artifacts` | `Vec<VersionedArtifact>` |
| `log_summary` | `String` |
| `success` | `bool` |

### `TargetScaffoldSummary`
_Source: `crates/mae-domain/src/ports.rs`_

| Field | Type |
| :--- | :--- |
| `files_generated` | `Vec<String>` |
| `target_crate_name` | `String` |
| `has_windows_subsystem` | `bool` |

### `BuildGateReport`
_Source: `crates/mae-domain/src/ports.rs`_

| Field | Type |
| :--- | :--- |
| `success` | `bool` |
| `compiler_messages` | `Vec<String>` |
| `clippy_clean` | `bool` |
| `fmt_clean` | `bool` |

### `CliArgument`
_Source: `crates/mae-domain/src/semantic_cli.rs`_

| Field | Type |
| :--- | :--- |
| `name` | `String` |
| `kind` | `CliArgumentKind` |
| `value_type` | `CliValueType` |
| `help` | `String` |
| `default_value` | `Option<String>` |
| `env_var_fallback` | `Option<String>` |

### `CliPerformanceContract`
_Source: `crates/mae-domain/src/semantic_cli.rs`_

| Field | Type |
| :--- | :--- |
| `min_speedup_basis_points` | `u32, // 100 = 1.0x, 150 = 1.5x, 200 = 2.0x` |
| `max_duration_ms` | `Option<u64>` |

### `CliCommandNode`
_Source: `crates/mae-domain/src/semantic_cli.rs`_

| Field | Type |
| :--- | :--- |
| `name` | `String` |
| `description` | `String` |
| `arguments` | `Vec<CliArgument>` |
| `subcommands` | `Vec<CliCommandNode>` |
| `concurrency` | `CliConcurrencyPattern` |

### `CliIoContract`
_Source: `crates/mae-domain/src/semantic_cli.rs`_

| Field | Type |
| :--- | :--- |
| `supports_stdin` | `bool` |
| `default_stdout_format` | `String` |
| `supported_formats` | `Vec<String>` |
| `stderr_is_diagnostic_only` | `bool` |

### `CliExitCodeMapping`
_Source: `crates/mae-domain/src/semantic_cli.rs`_

| Field | Type |
| :--- | :--- |
| `success` | `i32` |
| `argument_error` | `i32` |
| `io_error` | `i32` |
| `data_error` | `i32` |
| `stage_error` | `i32` |

### `CliSemanticModel`
_Source: `crates/mae-domain/src/semantic_cli.rs`_

| Field | Type |
| :--- | :--- |
| `program_name` | `String` |
| `version` | `String` |
| `description` | `String` |
| `root_command` | `CliCommandNode` |
| `io_contract` | `CliIoContract` |
| `exit_codes` | `CliExitCodeMapping` |
| `detected_framework` | `String` |
| `detected_gaps` | `Vec<CliGapReasonCode>` |
| `concurrency_patterns` | `Vec<CliConcurrencyPattern>` |
| `pipeline_capabilities` | `Vec<CliPipelineCapability>` |
| `performance_contract` | `Option<CliPerformanceContract>` |

### `PropDefinition`
_Source: `crates/mae-domain/src/semantic_ui.rs`_

| Field | Type |
| :--- | :--- |
| `name` | `String` |
| `prop_type` | `String` |
| `required` | `bool` |
| `default_value` | `Option<String>` |

### `UiElementNode`
_Source: `crates/mae-domain/src/semantic_ui.rs`_

| Field | Type |
| :--- | :--- |
| `kind` | `UiElementKind` |
| `label` | `String` |
| `aria_label` | `Option<String>` |
| `variant` | `Option<String>` |
| `options` | `Vec<String>` |
| `action_handler` | `Option<String>` |
| `bound_prop` | `Option<String>` |

### `ComponentNode`
_Source: `crates/mae-domain/src/semantic_ui.rs`_

| Field | Type |
| :--- | :--- |
| `id` | `String` |
| `name` | `String` |
| `props` | `Vec<PropDefinition>` |
| `children` | `Vec<String>` |
| `elements` | `Vec<UiElementNode>` |
| `source_path` | `String` |

### `StateField`
_Source: `crates/mae-domain/src/semantic_ui.rs`_

| Field | Type |
| :--- | :--- |
| `name` | `String` |
| `data_type` | `String` |
| `initial_value` | `String` |
| `hook_kind` | `String` |

### `EffectBinding`
_Source: `crates/mae-domain/src/semantic_ui.rs`_

| Field | Type |
| :--- | :--- |
| `id` | `String` |
| `dependencies` | `Vec<String>` |
| `kind` | `String` |
| `is_async` | `bool` |

### `InteractionBinding`
_Source: `crates/mae-domain/src/semantic_ui.rs`_

| Field | Type |
| :--- | :--- |
| `component_id` | `String` |
| `event_name` | `String` |
| `handler_name` | `String` |
| `state_transitions` | `Vec<String>` |

### `RouteDefinition`
_Source: `crates/mae-domain/src/semantic_ui.rs`_

| Field | Type |
| :--- | :--- |
| `path` | `String` |
| `view_component` | `String` |
| `params` | `Vec<String>` |

### `LayoutConstraint`
_Source: `crates/mae-domain/src/semantic_ui.rs`_

| Field | Type |
| :--- | :--- |
| `direction` | `String` |
| `spacing_px` | `f64` |
| `padding_px` | `f64` |
| `border_radius_px` | `f64` |
| `font_size_px` | `f64` |
| `scale_factor` | `f64` |
| `flex_wrap` | `bool` |
| `max_width_px` | `Option<f64>` |
| `responsive_rules` | `Vec<String>` |

### `StyleToken`
_Source: `crates/mae-domain/src/semantic_ui.rs`_

| Field | Type |
| :--- | :--- |
| `name` | `String` |
| `value` | `String` |

### `AssetEntry`
_Source: `crates/mae-domain/src/semantic_ui.rs`_

| Field | Type |
| :--- | :--- |
| `id` | `String` |
| `path` | `String` |
| `kind` | `String` |

### `ApiEndpointBinding`
_Source: `crates/mae-domain/src/semantic_ui.rs`_

| Field | Type |
| :--- | :--- |
| `method` | `String` |
| `url_or_path` | `String` |
| `source_file` | `String` |

### `SemanticUiModel`
_Source: `crates/mae-domain/src/semantic_ui.rs`_

| Field | Type |
| :--- | :--- |
| `platform` | `TargetPlatform` |
| `components` | `Vec<ComponentNode>` |
| `state_fields` | `Vec<StateField>` |
| `effects` | `Vec<EffectBinding>` |
| `interactions` | `Vec<InteractionBinding>` |
| `routes` | `Vec<RouteDefinition>` |
| `layout_constraints` | `Vec<LayoutConstraint>` |
| `style_tokens` | `Vec<StyleToken>` |
| `assets` | `Vec<AssetEntry>` |
| `api_endpoints` | `Vec<ApiEndpointBinding>` |

### `MigrationTask`
_Source: `crates/mae-domain/src/task.rs`_

| Field | Type |
| :--- | :--- |
| `id` | `TaskId` |
| `description` | `String` |
| `dependencies` | `Vec<TaskId>` |
| `required_contracts` | `Vec<ContractId>` |
| `input_artifacts` | `Vec<ArtifactId>` |
| `expected_outputs` | `Vec<String>` |
| `strategy` | `MigrationStrategy` |
| `state` | `TaskState` |
| `retry_count` | `u32` |
| `max_retries` | `u32` |

### `CoverageDisclosure`
_Source: `crates/mae-domain/src/verification.rs`_

| Field | Type |
| :--- | :--- |
| `declared_scenarios` | `Vec<String>` |
| `executed` | `Vec<String>` |
| `passed` | `Vec<String>` |
| `unexecuted` | `Vec<String>` |

### `EvidenceRecord`
_Source: `crates/mae-domain/src/verification.rs`_

| Field | Type |
| :--- | :--- |
| `contract_id` | `ContractId` |
| `verifier_id` | `String` |
| `category` | `VerificationCategory` |
| `source_revision` | `ArtifactRevision` |
| `target_revision` | `ArtifactRevision` |
| `status` | `VerificationStatus` |
| `coverage` | `CoverageDisclosure` |
| `summary` | `String` |
| `measurements` | `Vec<(String, f64)>` |
| `produced_files` | `Vec<String>` |

### `ScenarioTrace`
_Source: `crates/mae-verification/src/behavioral_verifier.rs`_

| Field | Type |
| :--- | :--- |
| `scenario_id` | `String` |
| `actions` | `Vec<String>` |
| `observed_states` | `Vec<(String, String)>` |

### `BehavioralDifferentialVerifier`
_Source: `crates/mae-verification/src/behavioral_verifier.rs`_

| Field | Type |
| :--- | :--- |
| `declared_scenarios` | `Vec<String>` |
| `source_traces` | `Vec<ScenarioTrace>` |
| `target_traces` | `Vec<ScenarioTrace>` |
| `allowed_normalizations` | `BTreeSet<String>` |
| `source_revision` | `ArtifactRevision` |

### `BuildVerifier`
_Source: `crates/mae-verification/src/build_verifier.rs`_

| Field | Type |
| :--- | :--- |
| `target_dir` | `PathBuf` |
| `execute_cargo_test` | `bool` |
| `source_revision` | `ArtifactRevision` |
| `is_cli_target` | `bool` |

### `CliDifferentialScenario`
_Source: `crates/mae-verification/src/cli_differential_verifier.rs`_

| Field | Type |
| :--- | :--- |
| `id` | `String` |
| `args` | `Vec<String>` |
| `stdin_data` | `Option<String>` |
| `expected_exit_code` | `Option<i32>` |
| `expected_stderr_substrings` | `Vec<String>` |
| `compared_files` | `Vec<String>` |
| `excluded_reason` | `Option<String>` |

### `CliScenarioResult`
_Source: `crates/mae-verification/src/cli_differential_verifier.rs`_

| Field | Type |
| :--- | :--- |
| `scenario_id` | `String` |
| `passed` | `bool` |
| `python_exit_code` | `i32` |
| `rust_exit_code` | `i32` |
| `discrepancy` | `Option<String>` |

### `CliDifferentialVerifier`
_Source: `crates/mae-verification/src/cli_differential_verifier.rs`_

| Field | Type |
| :--- | :--- |
| `configured_python_script` | `Option<String>` |
| `configured_rust_target_dir` | `Option<String>` |
| `configured_scenarios` | `Vec<CliDifferentialScenario>` |

### `ProcessResult`
_Source: `crates/mae-verification/src/cli_differential_verifier.rs`_

| Field | Type |
| :--- | :--- |
| `exit_code` | `i32` |
| `stdout` | `String` |
| `stderr` | `String` |
| `duration` | `std::time::Duration` |

### `NativeComplianceVerifier`
_Source: `crates/mae-verification/src/native_compliance.rs`_

| Field | Type |
| :--- | :--- |
| `target_dir` | `PathBuf` |
| `require_windows_subsystem` | `bool` |
| `require_linux_desktop_entry` | `bool` |
| `is_cli_target` | `bool` |
| `source_revision` | `ArtifactRevision` |

### `VisualSnapshot`
_Source: `crates/mae-verification/src/visual_verifier.rs`_

| Field | Type |
| :--- | :--- |
| `scenario_id` | `String` |
| `width` | `u32` |
| `height` | `u32` |
| `spacing_px` | `f64` |
| `padding_px` | `f64` |
| `border_radius_px` | `f64` |
| `font_size_px` | `f64` |
| `scale_factor` | `f64` |
| `primary_color` | `String` |
| `pixel_delta_ratio` | `f64` |

### `VisualParityVerifier`
_Source: `crates/mae-verification/src/visual_verifier.rs`_

| Field | Type |
| :--- | :--- |
| `baseline` | `VisualSnapshot` |
| `target` | `VisualSnapshot` |
| `target_dir` | `Option<PathBuf>` |
| `source_revision` | `ArtifactRevision` |

### `TestTargetDir`
_Source: `crates/mae-verification/tests/seam_cli_verification_tests.rs`_

| Field | Type |
| :--- | :--- |
| `path` | `PathBuf` |

### `FilterBarProps`
_Source: `fixtures/react-rust-slint/source/src/components/FilterBar.tsx`_

| Field | Type |
| :--- | :--- |
| `filterQuery` | `string` |

### `NavBarProps`
_Source: `fixtures/react-rust-slint/source/src/components/NavBar.tsx`_

| Field | Type |
| :--- | :--- |
| `activeRoute` | `string` |
| `title` | `string` |

### `NotificationsDrawerProps`
_Source: `fixtures/react-rust-slint/source/src/components/NotificationsDrawer.tsx`_

| Field | Type |
| :--- | :--- |
| `unreadCount` | `number` |
| `muted` | `boolean` |

### `StatusModalProps`
_Source: `fixtures/react-rust-slint/source/src/components/StatusModal.tsx`_

| Field | Type |
| :--- | :--- |
| `isOpen` | `boolean` |
| `message` | `string` |

### `TaskFormProps`
_Source: `fixtures/react-rust-slint/source/src/components/TaskForm.tsx`_

| Field | Type |
| :--- | :--- |
| `placeholder` | `string` |

### `AnalyticsViewProps`
_Source: `fixtures/react-rust-slint/source/src/views/AnalyticsView.tsx`_

| Field | Type |
| :--- | :--- |
| `timeRange` | `string` |
| `velocityScore` | `number` |

### `DashboardViewProps`
_Source: `fixtures/react-rust-slint/source/src/views/DashboardView.tsx`_

| Field | Type |
| :--- | :--- |
| `completionPercent` | `number` |
| `activeSprint` | `string` |

### `KanbanBoardViewProps`
_Source: `fixtures/react-rust-slint/source/src/views/KanbanBoardView.tsx`_

| Field | Type |
| :--- | :--- |
| `wipLimit` | `number` |
| `inProgressCount` | `number` |

### `SettingsViewProps`
_Source: `fixtures/react-rust-slint/source/src/views/SettingsView.tsx`_

| Field | Type |
| :--- | :--- |
| `themeMode` | `string` |
| `compactMode` | `boolean` |

### `TasksViewProps`
_Source: `fixtures/react-rust-slint/source/src/views/TasksView.tsx`_

| Field | Type |
| :--- | :--- |
| `totalTasks` | `number` |
| `selectedCount` | `number` |

### `Task`
_Source: `universal-migration-engine-docs/vendor/ponytail/hooks/band/board.ts`_

| Field | Type |
| :--- | :--- |
| `started` | `string` |
| `project` | `string` |
| `name` | `string` |
| `cost` | `number` |
| `turns` | `number` |
| `agentMinutes` | `number` |
| `tokens` | `number` |
| `reuse` | `number | null` |
| `tests` | `string` |
| `level` | `string` |
| `model` | `string` |

### `Hit`
_Source: `universal-migration-engine-docs/vendor/ponytail/hooks/band/metrics.ts`_

| Field | Type |
| :--- | :--- |
| `file` | `string; line: string; text: string` |

### `Col`
_Source: `universal-migration-engine-docs/vendor/ponytail/hooks/band/metrics.ts`_

| Field | Type |
| :--- | :--- |
| `key` | `string; label: string; value: string; sub: string; tone?: 'warning' | 'success' | 'error'` |

### `Usage`
_Source: `universal-migration-engine-docs/vendor/ponytail/hooks/band/metrics.ts`_

| Field | Type |
| :--- | :--- |
| `input_tokens` | `number; output_tokens: number; cache_read_input_tokens: number; cache_creation_input_tokens: number` |

### `Snapshot`
_Source: `universal-migration-engine-docs/vendor/ponytail/hooks/band/metrics.ts`_

| Field | Type |
| :--- | :--- |
| `key` | `string` |
| `started` | `string` |
| `project` | `string` |
| `name` | `string` |
| `session` | `string` |
| `level` | `string` |
| `model` | `string` |
| `cost` | `number` |
| `lastTurn` | `number | null` |
| `turns` | `number` |
| `agentMs` | `number` |
| `tokens` | `Tokens` |
| `reuse` | `number | null` |
| `reused` | `number` |
| `created` | `number` |
| `callersOpen` | `number` |
| `tests` | `string` |

### `WebhookRequest`
_Source: `universal-migration-engine-docs/vendor/ponytail/hooks/band/metrics.ts`_

| Field | Type |
| :--- | :--- |
| `url` | `string; init: { method: 'POST'; headers: Record<string, string>; body: string` |

### `Options`
_Source: `universal-migration-engine-docs/vendor/ponytail/hooks/band/register.tsx`_

| Field | Type |
| :--- | :--- |
| `readonly [field` | `string]: unknown` |

### `Tests`
_Source: `universal-migration-engine-docs/vendor/ponytail/hooks/band/types.d.ts`_

| Field | Type |
| :--- | :--- |
| `state` | `'none' | 'pass' | 'fail' | 'stale'` |
| `passed` | `number` |
| `failed` | `number` |

### `Tokens`
_Source: `universal-migration-engine-docs/vendor/ponytail/hooks/band/types.d.ts`_

| Field | Type |
| :--- | :--- |
| `input` | `number; output: number; cacheRead: number; cacheWrite: number` |

### `Band`
_Source: `universal-migration-engine-docs/vendor/ponytail/hooks/band/types.d.ts`_

| Field | Type |
| :--- | :--- |
| `level` | `string` |
| `model` | `string` |
| `cost` | `number` |
| `spent` | `number` |
| `turns` | `number` |
| `turnCosts` | `number[]` |
| `tokens` | `Tokens` |
| `busyMs` | `number` |
| `name` | `string` |
| `project` | `string` |
| `session` | `string` |
| `transcript` | `string` |
| `reused` | `string[]` |
| `created` | `string[]` |
| `dupes` | `{ name: string; like: string` |

### `PluginState`
_Source: `universal-migration-engine-docs/vendor/ponytail/hooks/band/types.d.ts`_

| Field | Type |
| :--- | :--- |
| `ponytail` | `{ band: Band` |

<!-- okf:generated:end -->
