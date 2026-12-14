# Databricks settings v2 (/api/2.1/settings/{name})

_Auto-generated on 2026-12-14T06:17:09Z._
_Catalog from `GET /api/2.1/settings-metadata`; status column from per-name probe against a Databricks host._
_360 entries. Use with the `databricks_workspace_setting_v2` Terraform resource._

Status legend: ✅ 200 set · 🟡 404 recognized but unset · ❌ other failure · - not probed

## Index by preview phase

- **BETA**: 169 settings
- **GA**: 165 settings
- **PRIVATE_PREVIEW**: 2 settings
- **PUBLIC_PREVIEW**: 24 settings

## Summary

| Name | Phase | Status | Display Name |
|---|---|---|---|
| [`1pass_elog_connector`](#1pass_elog_connector) | BETA | ✅ 200 | Lakeflow Connect for 1Password Event Logs |
| [`abac_on_views`](#abac_on_views) | GA | ✅ 200 | ABAC on Views |
| [`adobe_analytics_connector`](#adobe_analytics_connector) | BETA | ✅ 200 | Lakeflow Connect for Adobe Analytics |
| [`adobe_commerce_connector`](#adobe_commerce_connector) | BETA | ✅ 200 | Lakeflow Connect for Adobe Commerce |
| [`agent_memory_sessions`](#agent_memory_sessions) | BETA | ✅ 200 | Agent Memory Sessions |
| [`agent_monitoring`](#agent_monitoring) | BETA | ✅ 200 | Production Monitoring for MLflow |
| [`agents_obo`](#agents_obo) | PUBLIC_PREVIEW | ✅ 200 | Agent Framework: On-Behalf-Of-User Authorization |
| [`aha_connector`](#aha_connector) | BETA | ✅ 200 | Lakeflow Connect for Aha! |
| [`ai_classify`](#ai_classify) | GA | ✅ 200 | AI Classify |
| [`ai_decide`](#ai_decide) | GA | ✅ 200 | AI Decide |
| [`ai_diagnose`](#ai_diagnose) | BETA | ✅ 200 | AI Diagnose |
| [`ai_embed`](#ai_embed) | BETA | ✅ 200 | AI Embed |
| [`ai_enrich`](#ai_enrich) | BETA | ✅ 200 | Ai Enrich |
| [`ai_extract`](#ai_extract) | GA | ✅ 200 | AI Extract |
| [`ai_extract_precision_mode`](#ai_extract_precision_mode) | GA | ✅ 200 | AI Extract Precision Mode |
| [`ai_forecast_v2_ga`](#ai_forecast_v2_ga) | GA | ✅ 200 | AI Forecast V2 |
| [`ai_function_task`](#ai_function_task) | BETA | ✅ 200 | Lakeflow AI Function Task |
| [`ai_functions_batch_api`](#ai_functions_batch_api) | BETA | ✅ 200 | AI Functions Asynchronous API |
| [`ai_functions_rest_api`](#ai_functions_rest_api) | GA | ✅ 200 | AI Functions REST API |
| [`ai_gateway_ga_ws`](#ai_gateway_ga_ws) | GA | ✅ 200 | Unity AI Gateway |
| [`ai_mask_v2`](#ai_mask_v2) | BETA | ✅ 200 | Ai Mask V2 |
| [`ai_parse_document`](#ai_parse_document) | GA | ✅ 200 | AI ParseDocument |
| [`ai_prep_search`](#ai_prep_search) | BETA | ✅ 200 | AI Prep Search |
| [`ai_runtime_beta_features`](#ai_runtime_beta_features) | BETA | ✅ 200 | AI Runtime Beta Features |
| [`ai_search`](#ai_search) | BETA | ✅ 200 | ai_search() SQL Function |
| [`ai_search_quality_mode`](#ai_search_quality_mode) | BETA | ✅ 200 | AI Search Quality Mode |
| [`ai_top_drivers`](#ai_top_drivers) | BETA | ✅ 200 | Predictive AI Functions |
| [`ai_top_drivers_ga`](#ai_top_drivers_ga) | GA | ✅ 200 | AI Top Drivers |
| [`ai_transcribe`](#ai_transcribe) | BETA | ✅ 200 | Ai Transcribe |
| [`aibi_dash_embed_ws_acc_policy`](#aibi_dash_embed_ws_acc_policy) | GA | ✅ 200 | AI/BI Dashboard Embedding Access Policy |
| [`aibi_dash_embed_ws_apprvd_domains`](#aibi_dash_embed_ws_apprvd_domains) | GA | ✅ 200 | AI/BI Dashboard Embedding Approved Domains |
| [`aibi_dashboard_dlmv_materialization`](#aibi_dashboard_dlmv_materialization) | BETA | ✅ 200 | AI/BI Dashboard Materialization |
| [`aibi_dashboard_relationships`](#aibi_dashboard_relationships) | GA | ✅ 200 | AI/BI Dashboard Relationships |
| [`air_h100_multinode`](#air_h100_multinode) | GA | ✅ 200 | AI Runtime multi-node H100 |
| [`air_interactive`](#air_interactive) | GA | ✅ 200 | AI Runtime |
| [`akamai_waf_connector`](#akamai_waf_connector) | BETA | ✅ 200 | Lakeflow Connect for Akamai WAF |
| [`alerts_v2`](#alerts_v2) | GA | ✅ 200 | SQL Alerts V2 |
| [`alertv2_genie_analysis`](#alertv2_genie_analysis) | BETA | ✅ 200 | Alertv2 Genie Analysis |
| [`alertv2_job_task`](#alertv2_job_task) | GA | ✅ 200 | Alert Job Task |
| [`allowSpreadsheetWriteback`](#allowspreadsheetwriteback) | GA | ✅ 200 | Allow spreadsheet writeback |
| [`allowedAppsUserApiScopes`](#allowedappsuserapiscopes) | GA | ✅ 200 | Restrict OAuth scopes for apps to selected values |
| [`amplitude_connector`](#amplitude_connector) | BETA | ✅ 200 | Lakeflow Connect for Amplitude |
| [`anaplan_connector`](#anaplan_connector) | BETA | ✅ 200 | Lakeflow Connect for Anaplan |
| [`anomaly_detection_ws`](#anomaly_detection_ws) | GA | ✅ 200 | Data quality monitoring with anomaly detection (workspace level) |
| [`anthropic_connector`](#anthropic_connector) | BETA | ✅ 200 | Lakeflow Connect for Anthropic |
| [`anysphere_connector`](#anysphere_connector) | BETA | ✅ 200 | Lakeflow Connect for Anysphere Audit Logs |
| [`anysphere_org_connector`](#anysphere_org_connector) | BETA | ✅ 200 | Lakeflow Connect for Anysphere Org |
| [`apps_otel`](#apps_otel) | GA | ✅ 200 | OpenTelemetry for Databricks Apps |
| [`apps_security_scan`](#apps_security_scan) | BETA | ✅ 200 | Apps Security Scan |
| [`asana_connector`](#asana_connector) | BETA | ✅ 200 | Lakeflow Connect for Asana |
| [`atlassian_audit_logs_connector`](#atlassian_audit_logs_connector) | BETA | ✅ 200 | Lakeflow Connect for Atlassian Audit Logs |
| [`authoring_context`](#authoring_context) | PUBLIC_PREVIEW | ✅ 200 | Focused notebook & file editor for Git folders |
| [`auto_cdf`](#auto_cdf) | GA | ✅ 200 | Auto-CDF (Change Data Feed) |
| [`automatic_cluster_update`](#automatic_cluster_update) | GA | ✅ 200 | Automatic cluster update |
| [`azure_devops_connector`](#azure_devops_connector) | BETA | ✅ 200 | Lakeflow Connect for Azure DevOps |
| [`bing_ads_connector`](#bing_ads_connector) | BETA | ✅ 200 | LakeFlow Connect for Microsoft/Bing Advertising |
| [`box_audit_logs_connector`](#box_audit_logs_connector) | BETA | ✅ 200 | Lakeflow Connect for Box Audit Logs |
| [`can_view_cluster_permission`](#can_view_cluster_permission) | GA | ✅ 200 | Can view compute permission |
| [`celigo_connector`](#celigo_connector) | BETA | ✅ 200 | Lakeflow Connect for Celigo |
| [`cld_to_volumes`](#cld_to_volumes) | GA | ✅ 200 | Cluster Log Delivery to UC Volumes |
| [`collaboration_platform_connectivity`](#collaboration_platform_connectivity) | GA | ✅ 200 | Allowed collaboration platforms |
| [`collaboration_platform_message_visibility`](#collaboration_platform_message_visibility) | GA | ✅ 200 | Allow public messages in collaboration platforms |
| [`column_updates`](#column_updates) | BETA | ✅ 200 | Efficient Column Updates |
| [`compute_agent`](#compute_agent) | BETA | ✅ 200 | Compute Agent |
| [`conn_cdc_col_select`](#conn_cdc_col_select) | PUBLIC_PREVIEW | ✅ 200 | Lakeflow Connect Column Selection for Database Sources |
| [`corv_preserve_metadata`](#corv_preserve_metadata) | GA | ✅ 200 | CREATE OR REPLACE VIEW preserves grants, tags and comments |
| [`cribl_connector`](#cribl_connector) | BETA | ✅ 200 | Lakeflow Connect for Cribl |
| [`cstrike_connector`](#cstrike_connector) | BETA | ✅ 200 | Lakeflow Connect for CrowdStrike |
| [`custom_apps_preview`](#custom_apps_preview) | GA | ✅ 200 | Databricks Apps |
| [`custom_llm_serving`](#custom_llm_serving) | PUBLIC_PREVIEW | ✅ 200 | Custom LLM Serving for Databricks Model Serving |
| [`customerApprovedWSLoginExpirationTime`](#customerapprovedwsloginexpirationtime) | GA | ✅ 200 | Workspace access for Databricks personnel |
| [`customerlake_campaigns`](#customerlake_campaigns) | BETA | ✅ 200 | CustomerLake Campaign Agents |
| [`dabs_templates`](#dabs_templates) | GA | ✅ 200 | Custom bundle templates in the workspace |
| [`dabs_visual_edit`](#dabs_visual_edit) | PUBLIC_PREVIEW | ✅ 200 | Visual authoring: UI <> YAML Sync for DABs in the Workspace |
| [`dashboard_ai_insights`](#dashboard_ai_insights) | BETA | ✅ 200 | Dashboard AI Insights |
| [`dashboard_genie_default_enabled`](#dashboard_genie_default_enabled) | GA | ✅ 200 | Dashboard Genie Default Enabled |
| [`databricks_one`](#databricks_one) | GA | ✅ 200 | Databricks One |
| [`dataclassificationws`](#dataclassificationws) | GA | ✅ 200 | Data Classification |
| [`datascience_agent`](#datascience_agent) | GA | ✅ 200 | Genie Code |
| [`dbsql_5xl_pro`](#dbsql_5xl_pro) | PUBLIC_PREVIEW | ✅ 200 | 5XL PRO SQL Warehouse |
| [`dbsql_5xl_serverless`](#dbsql_5xl_serverless) | PUBLIC_PREVIEW | ✅ 200 | 5XL Serverless SQL Warehouse |
| [`dbt_cloud_task`](#dbt_cloud_task) | BETA | ✅ 200 | dbt platform task |
| [`dc_custom_tags`](#dc_custom_tags) | BETA | ✅ 200 | Extend Data Classification with Custom Classifiers |
| [`dc_view_scanning`](#dc_view_scanning) | BETA | ✅ 200 | Data Classification View Scanning |
| [`decfloat_type`](#decfloat_type) | BETA | ✅ 200 | DECFLOAT data type |
| [`default_namespace_ws`](#default_namespace_ws) | GA | ✅ 200 | Default Namespace |
| [`default_wh_setting`](#default_wh_setting) | GA | ✅ 200 | Default warehouse setting |
| [`deployment_history`](#deployment_history) | BETA | ✅ 200 | Deployment history |
| [`destination_type_asana`](#destination_type_asana) | BETA | ✅ 200 | Destination Type Asana |
| [`destination_type_databricks_app_slack`](#destination_type_databricks_app_slack) | GA | ✅ 200 | Destination Type Databricks App Slack |
| [`destination_type_databricks_app_teams`](#destination_type_databricks_app_teams) | GA | ✅ 200 | Destination Type Databricks App Teams |
| [`destination_type_generic_webhook_oauth`](#destination_type_generic_webhook_oauth) | GA | ✅ 200 | Destination Type Generic Webhook Oauth |
| [`destination_type_service_now`](#destination_type_service_now) | BETA | ✅ 200 | Destination Type ServiceNow |
| [`df_cache_serverless_gc`](#df_cache_serverless_gc) | PUBLIC_PREVIEW | ✅ 200 | DataFrame caching on serverless compute |
| [`direct_cdc_connector`](#direct_cdc_connector) | BETA | ✅ 200 | LakeFlow Connect for Direct Cdc Managed Ingestion Pipeline |
| [`disable_legacy_access`](#disable_legacy_access) | GA | ✅ 200 | Disable legacy access |
| [`disable_legacy_dbfs`](#disable_legacy_dbfs) | GA | ✅ 200 | Disable DBFS root and mounts |
| [`discover_page`](#discover_page) | GA | ✅ 200 | Discover Page |
| [`domain_recommendations`](#domain_recommendations) | GA | ✅ 200 | Domain Recommendations |
| [`dqm_percent_null_v2`](#dqm_percent_null_v2) | BETA | ✅ 200 | Experimental Data Quality Monitoring checks |
| [`ds_v2_join_pushdown`](#ds_v2_join_pushdown) | PUBLIC_PREVIEW | ✅ 200 | Join Pushdown for Federated Queries |
| [`dynamics_connector`](#dynamics_connector) | GA | ✅ 200 | Lakeflow Connect for Dynamics 365 |
| [`embedded_genie`](#embedded_genie) | GA | ✅ 200 | Embed Genie as an iframe |
| [`enableAutoNodeTypeFlexibility`](#enableautonodetypeflexibility) | GA | ✅ 200 | Enable auto flexible node types |
| [`enableDatabricksAutologgingAdminConf`](#enabledatabricksautologgingadminconf) | GA | ✅ 200 | Databricks Autologging |
| [`enableDcs`](#enabledcs) | GA | ✅ 200 | Databricks Container Services |
| [`enableExportNotebook`](#enableexportnotebook) | GA | ✅ 200 | Notebook exporting |
| [`enableFileStoreEndpoint`](#enablefilestoreendpoint) | GA | ✅ 200 | FileStore endpoint |
| [`enableGitProxy`](#enablegitproxy) | GA | ✅ 200 | Git proxy |
| [`enableNotebookTableClipboard`](#enablenotebooktableclipboard) | GA | ✅ 200 | Results table clipboard features |
| [`enableResultsDownloading`](#enableresultsdownloading) | GA | ✅ 200 | Notebook results download |
| [`enableTokensConfig`](#enabletokensconfig) | GA | ✅ 200 | Personal access tokens |
| [`enableUploadDataUis`](#enableuploaddatauis) | GA | ✅ 200 | Upload data using the UI |
| [`enable_artifact_registry`](#enable_artifact_registry) | GA | ✅ 200 | Databricks Artifact Registry |
| [`enable_dcs_vnext`](#enable_dcs_vnext) | BETA | ✅ 200 | DCS-vNext |
| [`enable_dlmv_aibi`](#enable_dlmv_aibi) | GA | ✅ 200 | Enable Dashboard Local Metric Views in AI/BI Dashboards |
| [`enable_genie_artifacts`](#enable_genie_artifacts) | BETA | ✅ 200 | Artifacts |
| [`enable_genie_web_search`](#enable_genie_web_search) | GA | ✅ 200 | Web search in Genie Code and Genie One |
| [`enable_github_webhook_app_deployments`](#enable_github_webhook_app_deployments) | GA | ✅ 200 | Databricks Apps - Webhook-Triggered Deployments (GitHub, Azure DevOps) |
| [`enable_hscaling_apps`](#enable_hscaling_apps) | GA | ✅ 200 | Apps Horizontal Scaling |
| [`enable_lakeview_tags`](#enable_lakeview_tags) | GA | ✅ 200 | Tagging support for workspace scoped assets |
| [`enable_obo_user_apps`](#enable_obo_user_apps) | GA | ✅ 200 | Databricks Apps - On-Behalf-Of User Authorization |
| [`enable_workspace_repo_configuration`](#enable_workspace_repo_configuration) | GA | ✅ 200 | Enable Workspace Repo Configuration for Databricks Apps |
| [`enforceGitAppDeployments`](#enforcegitappdeployments) | GA | ✅ 200 | Only allow app deployments from Git |
| [`enforce_ai_gateway_v3_only`](#enforce_ai_gateway_v3_only) | GA | ✅ 200 | Enforce Unity Gateway |
| [`envs_on_classic`](#envs_on_classic) | PUBLIC_PREVIEW | ✅ 200 | Environments on Standard Compute |
| [`excel_connector_flip`](#excel_connector_flip) | GA | ✅ 200 | Excel Add-In |
| [`excl_data_access`](#excl_data_access) | GA | ✅ 200 | Role-based access control (RBAC) |
| [`exp_sp_token_notif`](#exp_sp_token_notif) | GA | ✅ 200 | Expiring service principal access token notifications |
| [`expanded_consumer_entitlement_policy_for_workspace`](#expanded_consumer_entitlement_policy_for_workspace) | BETA | ✅ 200 | Expanded Consumer Entitlement Policy For Workspace |
| [`external_access_to_managed_delta`](#external_access_to_managed_delta) | GA | ✅ 200 | External Access to Unity Catalog Managed Delta Table |
| [`external_access_to_views_via_irc`](#external_access_to_views_via_irc) | BETA | ✅ 200 | External Access to Views via Iceberg REST Catalog |
| [`external_engine_fgac`](#external_engine_fgac) | GA | ✅ 200 | Cross-engine ABAC |
| [`feature_views_advanced_2`](#feature_views_advanced_2) | BETA | ✅ 200 | Feature Views Advanced Functionality |
| [`file_type`](#file_type) | BETA | ✅ 200 | File type |
| [`filebrowser_tree`](#filebrowser_tree) | PUBLIC_PREVIEW | ✅ 200 | Tree view of the side panel file browser |
| [`filesapi_on_rig`](#filesapi_on_rig) | GA | ✅ 200 | Files API V3 with Large File Upload Support |
| [`fine_grained_dml`](#fine_grained_dml) | GA | ✅ 200 | Fine-Grained DML Privileges |
| [`flows_in_uc`](#flows_in_uc) | BETA | ✅ 200 | SDP Flows in Unity Catalog |
| [`fmapi_qwen3_instruct`](#fmapi_qwen3_instruct) | PUBLIC_PREVIEW | ✅ 200 | Enable Extended Models |
| [`for_each_task_values`](#for_each_task_values) | BETA | ✅ 200 | For each task - Task values support |
| [`fstore_decl_fw`](#fstore_decl_fw) | GA | ✅ 200 | Feature Views (Batch) |
| [`fstore_decl_strm_fw`](#fstore_decl_strm_fw) | GA | ✅ 200 | Feature Store Streaming Feature Views |
| [`full_screen_genie_code`](#full_screen_genie_code) | GA | ✅ 200 | Full Page Genie Code |
| [`full_text_search_index`](#full_text_search_index) | BETA | ✅ 200 | SQL: Full-Text Search Index for UC managed tables |
| [`gdrive_connector`](#gdrive_connector) | GA | ✅ 200 | Lakeflow Connect for Google Drive |
| [`generic_lfc`](#generic_lfc) | BETA | ✅ 200 | Lakeflow Connect Community Connectors |
| [`genie_agent_api_v2`](#genie_agent_api_v2) | GA | ✅ 200 | Genie Agent Api V2 |
| [`genie_agent_guided_setup`](#genie_agent_guided_setup) | PUBLIC_PREVIEW | ✅ 200 | Genie Agent Guided Setup |
| [`genie_agent_subagents`](#genie_agent_subagents) | BETA | ✅ 200 | Genie Agent Subagents |
| [`genie_agents_fastmode`](#genie_agents_fastmode) | GA | ✅ 200 | Genie Agents Flash Mode |
| [`genie_bi_migration`](#genie_bi_migration) | GA | ✅ 200 | Import from External BI to AI/BI |
| [`genie_chat_sharing`](#genie_chat_sharing) | GA | ✅ 200 | Genie Chat Sharing |
| [`genie_code_automations`](#genie_code_automations) | GA | ✅ 200 | Genie Code Scheduled Tasks |
| [`genie_code_execution`](#genie_code_execution) | GA | ✅ 200 | Code execution in Genie One |
| [`genie_code_job_task`](#genie_code_job_task) | GA | ✅ 200 | Genie Code Job Task |
| [`genie_code_tracing`](#genie_code_tracing) | BETA | ✅ 200 | Genie Code Tracing |
| [`genie_deep_research`](#genie_deep_research) | GA | ✅ 200 | Genie Agent |
| [`genie_inspect_answer`](#genie_inspect_answer) | PUBLIC_PREVIEW | ✅ 200 | Genie Answer Inspection |
| [`genie_one_api`](#genie_one_api) | BETA | ✅ 200 | Genie One API |
| [`genie_one_file_upload`](#genie_one_file_upload) | GA | ✅ 200 | Genie One File Upload |
| [`genie_one_mcp`](#genie_one_mcp) | GA | ✅ 200 | Genie One Mcp |
| [`genie_one_user_memory`](#genie_one_user_memory) | GA | ✅ 200 | Genie One Memory |
| [`genie_ontology_snippets`](#genie_ontology_snippets) | GA | ✅ 200 | Genie Ontology snippets |
| [`genie_spaces_agentic_api`](#genie_spaces_agentic_api) | GA | ✅ 200 | Agent Mode APIs for Genie Agents |
| [`genie_tracing`](#genie_tracing) | BETA | ✅ 200 | Genie One Tracing |
| [`genie_uc_skills`](#genie_uc_skills) | BETA | ✅ 200 | Unity Gateway skills in Genie |
| [`genie_unstructured_files_in_deepresearch_mode`](#genie_unstructured_files_in_deepresearch_mode) | GA | ✅ 200 | Upload Local PDFs to Genie Agents |
| [`gitProxyClusterId`](#gitproxyclusterid) | GA | ✅ 200 | Git proxy cluster ID |
| [`github_connector`](#github_connector) | BETA | ✅ 200 | Lakeflow Connect for Github |
| [`gitlab_connector`](#gitlab_connector) | BETA | ✅ 200 | Lakeflow Connect for GitLab |
| [`gmail_connector`](#gmail_connector) | BETA | ✅ 200 | Lakeflow Connect for Gmail |
| [`google_ads_connector`](#google_ads_connector) | BETA | ✅ 200 | Lakeflow Connect for Google Ads |
| [`google_analytics_aggregated_connector`](#google_analytics_aggregated_connector) | BETA | ✅ 200 | Lakeflow Connect for Google Analytics Aggregated |
| [`google_search_console_connector`](#google_search_console_connector) | BETA | ✅ 200 | Lakeflow Connect for Google Search Console |
| [`google_workspace_connector`](#google_workspace_connector) | BETA | ✅ 200 | Lakeflow Connect for Google Workspace |
| [`governed_vibe_coding`](#governed_vibe_coding) | BETA | ✅ 200 | Governed agentic app-building |
| [`hspot_mktg_connector`](#hspot_mktg_connector) | GA | ✅ 200 | Lakeflow Connect for HubSpot |
| [`hubspot_connector_crm_objects`](#hubspot_connector_crm_objects) | BETA | ✅ 200 | Hubspot Connector CRM Hub Objects |
| [`icebergv3`](#icebergv3) | GA | ✅ 200 | Iceberg V3 |
| [`integrated_cdc_mysql_connector`](#integrated_cdc_mysql_connector) | GA | ✅ 200 | LakeFlow Connect for Integrated Cdc MySQL Connector |
| [`integrated_cdc_oracle_connector`](#integrated_cdc_oracle_connector) | BETA | ✅ 200 | LakeFlow Connect for Integrated Cdc Oracle Connector |
| [`integrated_cdc_postgres_connector`](#integrated_cdc_postgres_connector) | BETA | ✅ 200 | LakeFlow Connect for Integrated Cdc Postgres Connector |
| [`ip_functions`](#ip_functions) | GA | ✅ 200 | Ip Functions |
| [`irc_tag_exchange`](#irc_tag_exchange) | BETA | ✅ 200 | Tag Exchange via Iceberg REST Catalog |
| [`jdbc_connector`](#jdbc_connector) | GA | ✅ 200 | Custom JDBC on UC Compute |
| [`jdbc_oauth_m2m_connector`](#jdbc_oauth_m2m_connector) | GA | ✅ 200 | OAuth M2M Support for Custom JDBC on UC Compute |
| [`jira_connector`](#jira_connector) | BETA | ✅ 200 | Lakeflow Connect for Jira |
| [`job_cluster_default_auto_data_security_mode`](#job_cluster_default_auto_data_security_mode) | GA | ✅ 200 | Job cluster default auto data security mode |
| [`job_completion_triggers`](#job_completion_triggers) | BETA | ✅ 200 | Job Completion Triggers |
| [`jobs_disabled_tasks`](#jobs_disabled_tasks) | GA | ✅ 200 | Disabled tasks in Lakeflow Jobs |
| [`jobs_serverless_managed_base_environments`](#jobs_serverless_managed_base_environments) | BETA | ✅ 200 | Serverless workspace base environment support in Jobs |
| [`kafka_connector`](#kafka_connector) | BETA | ✅ 200 | Lakeflow Connect for Kafka |
| [`lakebase_accel_sync`](#lakebase_accel_sync) | GA | ✅ 200 | LTAP Direct Writes |
| [`lakebase_cdf`](#lakebase_cdf) | PUBLIC_PREVIEW | ✅ 200 | Lakebase CDF |
| [`lakebase_insights`](#lakebase_insights) | BETA | ✅ 200 | Lakebase Insights |
| [`lakebase_neoreyden`](#lakebase_neoreyden) | BETA | ✅ 200 | Lakehouse//RT for Lakebase |
| [`lakebase_otel_integration`](#lakebase_otel_integration) | BETA | ✅ 200 | Lakebase OpenTelemetry Integration |
| [`lakebase_search`](#lakebase_search) | GA | ✅ 200 | Lakebase Search |
| [`lakebase_system_table_o11y`](#lakebase_system_table_o11y) | BETA | ✅ 200 | Lakebase Observability in System Tables |
| [`lakebridge`](#lakebridge) | GA | ✅ 200 | Agentic Converter in Genie Code |
| [`lakeflow_assets_in_workspace`](#lakeflow_assets_in_workspace) | BETA | ✅ 200 | Jobs & Pipelines in folders |
| [`lakeflow_new_jobs_ui`](#lakeflow_new_jobs_ui) | GA | ✅ 200 | Lakeflow Jobs UI |
| [`lakeflow_qbc`](#lakeflow_qbc) | GA | ✅ 200 | Lakeflow Connect Query Based Connectors |
| [`lakeflow_runs_list`](#lakeflow_runs_list) | GA | ✅ 200 | Unified Runs List |
| [`lakehouse_replay`](#lakehouse_replay) | PUBLIC_PREVIEW | ✅ 200 | Lakehouse Replay |
| [`lakewatch`](#lakewatch) | BETA | ✅ 200 | Lakewatch |
| [`lf_continuous_unif`](#lf_continuous_unif) | GA | ✅ 200 | Continuous Declarative Pipelines: Standard mode and improved notifications |
| [`lf_pipelines_auth`](#lf_pipelines_auth) | GA | ✅ 200 | Lakeflow Pipelines Editor |
| [`linkedin_ads_connector`](#linkedin_ads_connector) | BETA | ✅ 200 | Lakeflow Connect for Linkedin Ads  |
| [`llm_proxy_partner_powered`](#llm_proxy_partner_powered) | GA | ✅ 200 | Partner-powered AI features |
| [`m365_alogs_connector`](#m365_alogs_connector) | BETA | ✅ 200 | Lakeflow Connect for Microsoft 365 Unified Audit Logs |
| [`managed_mcp_servers`](#managed_mcp_servers) | PUBLIC_PREVIEW | ✅ 200 | Managed MCP Servers |
| [`marketo_connector`](#marketo_connector) | BETA | ✅ 200 | Lakeflow Connect for Marketo |
| [`marketplace_app_install`](#marketplace_app_install) | PUBLIC_PREVIEW | ✅ 200 | Marketplace - Install Databricks Apps |
| [`match_recognize`](#match_recognize) | PUBLIC_PREVIEW | ✅ 200 | Match Recognize |
| [`math_in_parameters`](#math_in_parameters) | BETA | ✅ 200 | Math in Parameters – Expression support in job parameters |
| [`mcp_tools_in_genie_agents`](#mcp_tools_in_genie_agents) | GA | ✅ 200 | MCP tools in Genie Agents |
| [`meta_ads_connector`](#meta_ads_connector) | BETA | ✅ 200 | Lakeflow Connect for Meta Ads |
| [`metadata_automations`](#metadata_automations) | BETA | ✅ 200 | Tag Automations |
| [`microsoft_entra_id`](#microsoft_entra_id) | BETA | ✅ 200 | Lakeflow Connect for Microsoft Entra ID |
| [`migration_for_integrated_cdc_mysql_connector`](#migration_for_integrated_cdc_mysql_connector) | BETA | ✅ 200 | Migration For Integrated Cdc Mysql Connector |
| [`migration_for_integrated_cdc_oracle_connector`](#migration_for_integrated_cdc_oracle_connector) | BETA | ✅ 200 | Migration For Integrated Cdc Oracle Connector |
| [`migration_for_integrated_cdc_postgres_connector`](#migration_for_integrated_cdc_postgres_connector) | BETA | ✅ 200 | Migration For Integrated Cdc Postgres Connector |
| [`migration_for_integrated_cdc_sql_server_connector`](#migration_for_integrated_cdc_sql_server_connector) | BETA | ✅ 200 | Migration For Integrated Cdc Sql Server Connector |
| [`mlflowModelRegistryEmailNotificationsEnabled`](#mlflowmodelregistryemailnotificationsenabled) | GA | ✅ 200 | MLflow model registry email notifications |
| [`mlflow_experiment_issues_tab`](#mlflow_experiment_issues_tab) | BETA | ✅ 200 | MLflow Issue Detection |
| [`mlflow_logged_models`](#mlflow_logged_models) | GA | ✅ 200 | Models in Unity Catalog: Deployment Jobs |
| [`mlflow_managed_compute`](#mlflow_managed_compute) | PUBLIC_PREVIEW | ✅ 200 | Managed Warehouse for MLflow |
| [`mlflow_review_queues`](#mlflow_review_queues) | BETA | ✅ 200 | MLflow Review Queues |
| [`model_triggers`](#model_triggers) | BETA | ✅ 200 | Model update job triggers |
| [`monday_com_connector`](#monday_com_connector) | BETA | ✅ 200 | Lakeflow Connect for Monday.com |
| [`ms_graph_logs_connector`](#ms_graph_logs_connector) | BETA | ✅ 200 | Lakeflow Connect for Microsoft Graph Logs |
| [`multiple_git_creds`](#multiple_git_creds) | GA | ✅ 200 | Multiple Git Credentials |
| [`multiple_triggers`](#multiple_triggers) | GA | ✅ 200 | Multiple Triggers |
| [`netskope_logs_connector`](#netskope_logs_connector) | BETA | ✅ 200 | Lakeflow Connect for Netskope Logs |
| [`netsuite_connector`](#netsuite_connector) | GA | ✅ 200 | Lakeflow Connect for Netsuite |
| [`new_policy_form`](#new_policy_form) | GA | ✅ 200 | New compute policy form |
| [`notebooks`](#notebooks) | BETA | ✅ 200 | Migration Projects Experimental Features |
| [`notion_connector`](#notion_connector) | BETA | ✅ 200 | Lakeflow Connect for Notion |
| [`object_metadata_column`](#object_metadata_column) | PUBLIC_PREVIEW | ✅ 200 | Object Metadata Column |
| [`okta_connector`](#okta_connector) | BETA | ✅ 200 | Lakeflow Connect for Okta |
| [`okta_slogs_connector`](#okta_slogs_connector) | BETA | ✅ 200 | Lakeflow Connect for Okta System Logs |
| [`oltp_database`](#oltp_database) | GA | ✅ 200 | Lakebase Postgres |
| [`omnigents`](#omnigents) | BETA | ✅ 200 | Omnigent |
| [`one_chat`](#one_chat) | GA | ✅ 200 | New chat experience in Genie |
| [`onedrive_connector`](#onedrive_connector) | BETA | ✅ 200 | Lakeflow Connect for OneDrive For Business |
| [`openai_connector`](#openai_connector) | BETA | ✅ 200 | Lakeflow Connect for OpenAI  |
| [`operationalEmailCustomRecipient`](#operationalemailcustomrecipient) | GA | ✅ 200 | Operational emails |
| [`optimize_extended`](#optimize_extended) | BETA | ✅ 200 | Optimize Extended |
| [`oracle_eloqua_connector`](#oracle_eloqua_connector) | BETA | ✅ 200 | Lakeflow Connect for Oracle Eloqua |
| [`otel_collector`](#otel_collector) | GA | ✅ 200 | OpenTelemetry on Databricks |
| [`otel_model_serving`](#otel_model_serving) | GA | ✅ 200 | OpenTelemetry for Databricks Model Serving |
| [`outlook_connector`](#outlook_connector) | BETA | ✅ 200 | Lakeflow Connect for Outlook |
| [`pagerduty_connector`](#pagerduty_connector) | BETA | ✅ 200 | Lakeflow Connect for PagerDuty |
| [`palantir_connector`](#palantir_connector) | GA | ✅ 200 | Palantir Federation |
| [`pat_autoscoping`](#pat_autoscoping) | GA | ✅ 200 | Personal access tokens auto-scoping |
| [`paypal_connector`](#paypal_connector) | BETA | ✅ 200 | Lakeflow Connect for PayPal |
| [`pendo_connector`](#pendo_connector) | BETA | ✅ 200 | Lakeflow Connect for Pendo |
| [`personalized_genie_one_starter_questions`](#personalized_genie_one_starter_questions) | GA | ✅ 200 | Personalized Genie One Starter Questions |
| [`pipeline_parameters`](#pipeline_parameters) | GA | ✅ 200 | Spark Declarative Pipeline Parameters |
| [`pipelines_user_facing_testing`](#pipelines_user_facing_testing) | BETA | ✅ 200 | Pipelines Unit Testing |
| [`pkg_repo_api_cluster`](#pkg_repo_api_cluster) | GA | ✅ 200 | Default Python package repositories in clusters created via API |
| [`pkg_repo_dlt`](#pkg_repo_dlt) | GA | ✅ 200 | Default Python package repositories in Spark Declarative Pipelines |
| [`pkg_repo_ui_cluster`](#pkg_repo_ui_cluster) | GA | ✅ 200 | Default Python package repositories in clusters created via UI |
| [`port_fwd_serverless_enabled`](#port_fwd_serverless_enabled) | GA | ✅ 200 | Port forwarding to serverless compute |
| [`power_bi_task`](#power_bi_task) | PUBLIC_PREVIEW | ✅ 200 | Power BI task type |
| [`productboard_connector`](#productboard_connector) | BETA | ✅ 200 | Lakeflow Connect for Productboard |
| [`project_scoped_shared_compute`](#project_scoped_shared_compute) | BETA | ✅ 200 | Project-Scoped Shared Compute |
| [`publish_metric_view_to_powerbi`](#publish_metric_view_to_powerbi) | GA | ✅ 200 | Publish Metric View To Powerbi |
| [`python_operator_task`](#python_operator_task) | BETA | ✅ 200 | Lakeflow Integrations |
| [`query_perf_insights`](#query_perf_insights) | GA | ✅ 200 | Query performance insights |
| [`quickbooks_connector`](#quickbooks_connector) | BETA | ✅ 200 | Lakeflow Connect for QuickBooks |
| [`rabbitmq_connector`](#rabbitmq_connector) | BETA | ✅ 200 | Lakeflow Connector for RabbitMQ |
| [`reddit_ads_connector`](#reddit_ads_connector) | BETA | ✅ 200 | Lakeflow Connect for Reddit Ads |
| [`register_managed_iceberg`](#register_managed_iceberg) | PRIVATE_PREVIEW | ✅ 200 | Register Iceberg Tables as Unity Catalog Managed Iceberg Tables |
| [`remote_ds_writes`](#remote_ds_writes) | GA | ✅ 200 | Remote data sources write support on serverless compute |
| [`remote_query_tvf`](#remote_query_tvf) | GA | ✅ 200 | Enables remote query table-valued function (remote_query). |
| [`repo_allowlist_permission`](#repo_allowlist_permission) | GA | ✅ 200 | Git URL allowlist permission |
| [`reposIpynbResultsExportPermissions`](#reposipynbresultsexportpermissions) | GA | ✅ 200 | Allow repos to export IPYNB output |
| [`reranker_finetuning`](#reranker_finetuning) | BETA | ✅ 200 | Reranker Finetuning |
| [`restrict_workspace_admins`](#restrict_workspace_admins) | GA | ✅ 200 | Restrict Workspace Admins |
| [`scoped_pat`](#scoped_pat) | GA | ✅ 200 | Scoped personal access tokens |
| [`sdp_env_version`](#sdp_env_version) | BETA | ✅ 200 | SDP Environment Version |
| [`sdp_target_freshness`](#sdp_target_freshness) | BETA | ✅ 200 | SDP Target Freshness |
| [`sendgrid_connector`](#sendgrid_connector) | BETA | ✅ 200 | Lakeflow Connect for SendGrid |
| [`serverless_compute`](#serverless_compute) | GA | ✅ 200 | Serverless Compute Access Control |
| [`serverless_compute_rate_limit`](#serverless_compute_rate_limit) | BETA | ✅ 200 | Serverless Compute Rate Limit |
| [`serverless_jar_jobs`](#serverless_jar_jobs) | GA | ✅ 200 | Serverless JARs |
| [`serverless_job_env_vars`](#serverless_job_env_vars) | BETA | ✅ 200 | Environment variables in Lakeflow Jobs |
| [`serverless_log_delivery`](#serverless_log_delivery) | BETA | ✅ 200 | Serverless log delivery to Unity Catalog volumes |
| [`serverless_workload_observability`](#serverless_workload_observability) | GA | ✅ 200 | Improved Lakeflow Performance Observability |
| [`session_restore_for_serverless_jobs`](#session_restore_for_serverless_jobs) | PUBLIC_PREVIEW | ✅ 200 | Session restore for serverless jobs |
| [`sf_mktg_connector`](#sf_mktg_connector) | BETA | ✅ 200 | Lakeflow Connect for Salesforce Marketing Cloud |
| [`sharepoint_list_connector`](#sharepoint_list_connector) | BETA | ✅ 200 | SharePoint Lists Connector |
| [`shield_csp_enablement_ws_db`](#shield_csp_enablement_ws_db) | GA | ✅ 200 | Compliance security profile |
| [`shield_esm_enablement_ws_db`](#shield_esm_enablement_ws_db) | GA | ✅ 200 | Enhanced security monitoring |
| [`shopify_connector`](#shopify_connector) | BETA | ✅ 200 | Lakeflow Connect for Shopify |
| [`smartsheet_connector`](#smartsheet_connector) | BETA | ✅ 200 | Lakeflow Connect for Smartsheet |
| [`spark_connect_query_timeout`](#spark_connect_query_timeout) | GA | ✅ 200 | Serverless interactive execution timeout |
| [`sql_cond_triggers`](#sql_cond_triggers) | BETA | ✅ 200 | SQL conditions for triggers |
| [`square_connector`](#square_connector) | BETA | ✅ 200 | Lakeflow Connect for Square |
| [`standalone_mv_st_on_serverless_gc`](#standalone_mv_st_on_serverless_gc) | BETA | ✅ 200 | MV and ST in Serverless Notebooks and Jobs |
| [`storeInteractiveNotebookResultsInCustomerAccount`](#storeinteractivenotebookresultsincustomeraccount) | GA | ✅ 200 | Store interactive notebook results in customer account |
| [`strac_connector`](#strac_connector) | BETA | ✅ 200 | Lakeflow Connect for Strac |
| [`supervisor_api`](#supervisor_api) | BETA | ✅ 200 | Supervisor API |
| [`surveymonkey_connector`](#surveymonkey_connector) | BETA | ✅ 200 | Lakeflow Connect for SurveyMonkey |
| [`system_managed_job`](#system_managed_job) | BETA | ✅ 200 | System-Managed Job for Materialized Views & Streaming Tables |
| [`tag_propagation_workspace`](#tag_propagation_workspace) | BETA | ✅ 200 | Tag Propagation |
| [`teamdesk_connector`](#teamdesk_connector) | BETA | ✅ 200 | Lakeflow Connect for TeamDesk |
| [`third_party_agent_connectors`](#third_party_agent_connectors) | GA | ✅ 200 | Third Party Connectors for Agents |
| [`third_party_agent_connectors_glean`](#third_party_agent_connectors_glean) | BETA | ✅ 200 | Third Party Agent Connectors Glean |
| [`throughput_optimized_serving_backend`](#throughput_optimized_serving_backend) | BETA | ✅ 200 | Throughput Optimized Serving Backend for Databricks Model Serving |
| [`tiktok_ads_connector`](#tiktok_ads_connector) | BETA | ✅ 200 | Lakeflow Connect for TikTok Ads |
| [`time_travel_abac`](#time_travel_abac) | BETA | ✅ 200 | Time Travel on UC Managed Delta/Iceberg Tables with Attribute Based Access Controls |
| [`time_type`](#time_type) | BETA | ✅ 200 | Time data type |
| [`timestamp_nano`](#timestamp_nano) | BETA | ✅ 200 | Timestamp Nano |
| [`uc_external_secrets`](#uc_external_secrets) | GA | ✅ 200 | External secrets for Unity Catalog |
| [`uc_scala_udfs`](#uc_scala_udfs) | GA | ✅ 200 | Scala and Java UDFs in Unity Catalog |
| [`uc_secrets`](#uc_secrets) | GA | ✅ 200 | Secrets in Unity Catalog |
| [`uc_udf_dependencies`](#uc_udf_dependencies) | GA | ✅ 200 | Enhanced Python UDFs in Unity Catalog |
| [`ucmr_prompt_registry`](#ucmr_prompt_registry) | BETA | ✅ 200 | Managed MLflow Prompt Registry |
| [`unity_ai_gateway_service_policies`](#unity_ai_gateway_service_policies) | BETA | ✅ 200 | Unity Gateway Service Policies |
| [`unity_gateway_custom_python_service_policies`](#unity_gateway_custom_python_service_policies) | BETA | ✅ 200 | Unity Gateway Custom Python Service Policies |
| [`unity_gateway_managed_config`](#unity_gateway_managed_config) | BETA | ✅ 200 | Unity Gateway Managed Configuration |
| [`unregister_managed_iceberg`](#unregister_managed_iceberg) | PRIVATE_PREVIEW | ✅ 200 | Unregister Managed Iceberg Tables from Unity Catalog |
| [`user_isolation_ws_enable`](#user_isolation_ws_enable) | GA | ✅ 200 | Enforce user isolation |
| [`variant_shredding`](#variant_shredding) | GA | ✅ 200 | Variant Shredding for Optimized Read Performance on Semi-Structured Data |
| [`vector_index`](#vector_index) | BETA | ✅ 200 | SQL: Vector Index Optimization |
| [`vector_search_rerank`](#vector_search_rerank) | GA | ✅ 200 | Vector Search Reranker |
| [`vectorsearch_highqps`](#vectorsearch_highqps) | GA | ✅ 200 | Vector Search High QPS |
| [`veeva_connector`](#veeva_connector) | BETA | ✅ 200 | Lakeflow Connect for Veeva |
| [`verkada_connector`](#verkada_connector) | BETA | ✅ 200 | Lakeflow Connect for Verkada |
| [`vimeo_connector`](#vimeo_connector) | BETA | ✅ 200 | Lakeflow Connect for Vimeo |
| [`vs_autoeval`](#vs_autoeval) | BETA | ✅ 200 | AI Search: Quality Evaluation |
| [`vs_full_text`](#vs_full_text) | BETA | ✅ 200 | AI Search: Full-Text Search |
| [`warehouse_stmt_tmout`](#warehouse_stmt_tmout) | GA | ✅ 200 | Warehouse Statement Timeout |
| [`wday_act_connector`](#wday_act_connector) | BETA | ✅ 200 | Lakeflow Connect for Workday Activity Logging |
| [`wday_hcm_connector`](#wday_hcm_connector) | BETA | ✅ 200 | Lakeflow Connect for Workday HCM |
| [`wh_activity_details`](#wh_activity_details) | GA | ✅ 200 | Warehouse Activity Details |
| [`wiz_alogs_connector`](#wiz_alogs_connector) | BETA | ✅ 200 | Lakeflow Connect for Wiz Audit Logs |
| [`workday_data_connect_connector`](#workday_data_connect_connector) | BETA | ✅ 200 | Workday Data Connect Connector |
| [`workiva_connector`](#workiva_connector) | BETA | ✅ 200 | Lakeflow Connect for Workiva |
| [`workspace_dashboard_theme`](#workspace_dashboard_theme) | GA | ✅ 200 | AI/BI dashboard workspace theme |
| [`workspace_device_code_authorization`](#workspace_device_code_authorization) | GA | ✅ 200 | Workspace Device Code Authorization |
| [`workspace_label`](#workspace_label) | GA | ✅ 200 | Workspace Label |
| [`wsfs_git_cli`](#wsfs_git_cli) | PUBLIC_PREVIEW | ✅ 200 | Git CLI support for Git folders |
| [`wt_ws_enable`](#wt_ws_enable) | GA | ✅ 200 | Web terminal |
| [`xero_connector`](#xero_connector) | BETA | ✅ 200 | Lakeflow Connect for Xero |
| [`zdesk_supt_connector`](#zdesk_supt_connector) | GA | ✅ 200 | Lakeflow Connect for Zendesk Support |
| [`zerobus_avro_support`](#zerobus_avro_support) | BETA | ✅ 200 | Zerobus Ingest Avro Support |
| [`zerobus_default_storage_write`](#zerobus_default_storage_write) | GA | ✅ 200 | Zerobus Ingest Default Storage |
| [`zerobus_ingest_core`](#zerobus_ingest_core) | GA | ✅ 200 | Lakeflow Connect Zerobus Ingest |
| [`zerobus_kafka_endpoint`](#zerobus_kafka_endpoint) | GA | ✅ 200 | Zerobus Ingest Kafka Endpoint |
| [`zerobus_mqtt_endpoint`](#zerobus_mqtt_endpoint) | GA | ✅ 200 | Zerobus Ingest MQTT Endpoint |
| [`zerobus_rescue_column_json`](#zerobus_rescue_column_json) | GA | ✅ 200 | Zerobus Ingest Rescue Column JSON |
| [`zerobus_rescue_column_proto`](#zerobus_rescue_column_proto) | BETA | ✅ 200 | Zerobus Ingest Rescue Column Proto |
| [`zip_connector`](#zip_connector) | BETA | ✅ 200 | Lakeflow Connect for Zip |
| [`zoho_books_connector`](#zoho_books_connector) | BETA | ✅ 200 | Lakeflow Connect for Zoho Books |
| [`zoho_crm_connector`](#zoho_crm_connector) | BETA | ✅ 200 | Lakeflow Connect for Zoho CRM |

## Details

### `1pass_elog_connector`

- **Display name:** Lakeflow Connect for 1Password Event Logs
- **Phase:** BETA
- **Status:** ✅ 200

Ingest from 1Password Event Logs with a simple and efficient connector.

```json
{"boolean_val": {"value": true}}
```

### `abac_on_views`

- **Display name:** ABAC on Views
- **Phase:** GA
- **Status:** ✅ 200

Extends attribute-based access control (ABAC) row filters and column masks to views, in addition to tables. Requires Databricks Runtime 19 or above. Changes to this setting can take up to 30 minutes to apply. Please enable this feature together with 'CREATE OR REPLACE VIEW preserves grants, tags and comments'.

```json
{"boolean_val": {"value": true}}
```

### `adobe_analytics_connector`

- **Display name:** Lakeflow Connect for Adobe Analytics
- **Phase:** BETA
- **Status:** ✅ 200

Ingest from Adobe Analytics with a simple and efficient connector.

```json
{"boolean_val": {"value": true}}
```

### `adobe_commerce_connector`

- **Display name:** Lakeflow Connect for Adobe Commerce
- **Phase:** BETA
- **Status:** ✅ 200

Ingest from Adobe Commerce with a simple and efficient connector

```json
{"boolean_val": {"value": true}}
```

### `agent_memory_sessions`

- **Display name:** Agent Memory Sessions
- **Phase:** BETA
- **Status:** ✅ 200

Enable Agent Bricks Memory and Sessions, backed by Lakebase

```json
{"boolean_val": {"value": true}}
```

### `agent_monitoring`

- **Display name:** Production Monitoring for MLflow
- **Phase:** BETA
- **Status:** ✅ 200

This beta enables monitoring of any Generative AI app or agent deployed outside of Databricks OR on Databricks using MLflow 3.0. It provides developers with tools to track both performance metrics (latency, request volume, errors) and quality metrics (accuracy, correctness, compliance), allowing them to detect drift or regressions via LLM-based evaluations on production traffic. Developers can also deep dive into individual requests for debugging and improvement purposes, and export real-world logs into evaluation sets to drive continuous enhancements of their Generative AI applications.

```json
{"boolean_val": {"value": true}}
```

### `agents_obo`

- **Display name:** Agent Framework: On-Behalf-Of-User Authorization
- **Phase:** PUBLIC_PREVIEW
- **Status:** ✅ 200

This feature enables on-behalf-of-user authentication for generative AI agents deployed to Model Serving via Mosaic AI Agent Framework. When you deploy an agent to Model Serving that performs on-behalf of end user access using Mosaic AI agent framework, the agent will be able to access Databricks resources using the identity of the agent invoker.

```json
{"boolean_val": {"value": true}}
```

### `aha_connector`

- **Display name:** Lakeflow Connect for Aha!
- **Phase:** BETA
- **Status:** ✅ 200

Ingest from Aha! using a simple and efficient connector

```json
{"boolean_val": {"value": true}}
```

### `ai_classify`

- **Display name:** AI Classify
- **Phase:** GA
- **Status:** ✅ 200

The ai_classify() function enables you to classify input text directly in SQL using state-of-the-art generative AI models provided by Databricks Foundation Model APIs. By supplying a set of labels, you can declaratively assign categories to unstructured text.

```json
{"boolean_val": {"value": true}}
```

### `ai_decide`

- **Display name:** AI Decide
- **Phase:** GA
- **Status:** ✅ 200

ai_decide is an AI Function that makes fast decisions directly on your data. It takes unstructured text and returns structured decisions in a fraction of a second.

```json
{"boolean_val": {"value": true}}
```

### `ai_diagnose`

- **Display name:** AI Diagnose
- **Phase:** BETA
- **Status:** ✅ 200

AI Diagnose is an autonomous AI agent that investigates job failures and offers insight into why they happened.

```json
{"boolean_val": {"value": true}}
```

### `ai_embed`

- **Display name:** AI Embed
- **Phase:** BETA
- **Status:** ✅ 200

The ai_embed() SQL function creates vector embeddings for text using a Model Serving embedding endpoint, for semantic search, similarity, and RAG pipelines.

```json
{"boolean_val": {"value": true}}
```

### `ai_enrich`

- **Display name:** Ai Enrich
- **Phase:** BETA
- **Status:** ✅ 200

An entity enrichment primitive inside Databricks: given sparse or messy entity inputs, users can enrich those entities with structured fields grounded in knowledge sources such as web search , vector search and more

```json
{"boolean_val": {"value": true}}
```

### `ai_extract`

- **Display name:** AI Extract
- **Phase:** GA
- **Status:** ✅ 200

The ai_extract() function enables you to extract structured entities from unstructured text directly in SQL using state-of-the-art generative AI models provided by Databricks Foundation Model APIs. After specifying a target schema, you can declaratively transform raw text into structured outputs.

```json
{"boolean_val": {"value": true}}
```

### `ai_extract_precision_mode`

- **Display name:** AI Extract Precision Mode
- **Phase:** GA
- **Status:** ✅ 200

The AI Extract Precision mode is a new setting on the AI Extract function that provides customers with frontier document processing capabilities targeted for advanced use cases such as long documents, large schemas, and complex field logic.

```json
{"boolean_val": {"value": true}}
```

### `ai_forecast_v2_ga`

- **Display name:** AI Forecast V2
- **Phase:** GA
- **Status:** ✅ 200

Enables the v2 execution path of the AI_FORECAST SQL table-valued function on Databricks SQL.

```json
{"boolean_val": {"value": true}}
```

### `ai_function_task`

- **Display name:** Lakeflow AI Function Task
- **Phase:** BETA
- **Status:** ✅ 200

Lakeflow AI Function Task allows users to run scheduled AI Functions through Jobs UI and API

```json
{"boolean_val": {"value": true}}
```

### `ai_functions_batch_api`

- **Display name:** AI Functions Asynchronous API
- **Phase:** BETA
- **Status:** ✅ 200

The AI Functions Asynchronous API lets customers create, poll, list, and cancel asynchronous batch jobs that run AI Functions.

```json
{"boolean_val": {"value": true}}
```

### `ai_functions_rest_api`

- **Display name:** AI Functions REST API
- **Phase:** GA
- **Status:** ✅ 200

The AI Functions REST API allows customers to call AI Parse Document, AI Extract, and AI Classify through a REST API endpoint.

```json
{"boolean_val": {"value": true}}
```

### `ai_gateway_ga_ws`

- **Display name:** Unity AI Gateway
- **Phase:** GA
- **Status:** ✅ 200

Unity AI Gateway is the control plane for AI: it routes every model and MCP request, enforces rate limits and cost controls, applies service policies, and records usage — across any model provider and any coding agent.

```json
{"boolean_val": {"value": true}}
```

### `ai_mask_v2`

- **Display name:** Ai Mask V2
- **Phase:** BETA
- **Status:** ✅ 200

Enables ai_mask v2 to detect and mask sensitive information in text using predefined data classification labels in SQL.

```json
{"boolean_val": {"value": true}}
```

### `ai_parse_document`

- **Display name:** AI ParseDocument
- **Phase:** GA
- **Status:** ✅ 200

The ai_parse_document() function invokes a state-of-the-art generative AI model from Databricks Foundation Model APIs to extract structured content from unstructured documents.

```json
{"boolean_val": {"value": true}}
```

### `ai_prep_search`

- **Display name:** AI Prep Search
- **Phase:** BETA
- **Status:** ✅ 200

The ai_prep_search() function enables you to transform the output of ai_parse_document into a format optimized for vector search and information retrieval systems.

```json
{"boolean_val": {"value": true}}
```

### `ai_runtime_beta_features`

- **Display name:** AI Runtime Beta Features
- **Phase:** BETA
- **Status:** ✅ 200

This preview allows users to use AI Runtime Beta features in their workspaces.

```json
{"boolean_val": {"value": true}}
```

### `ai_search`

- **Display name:** ai_search() SQL Function
- **Phase:** BETA
- **Status:** ✅ 200

The ai_search() function brings production-quality agentic retrieval to SQL: given a natural-language query and one or more knowledge sources, it returns ranked, deduplicated documents optimized for retrieval and downstream LLM consumption.

```json
{"boolean_val": {"value": true}}
```

### `ai_search_quality_mode`

- **Display name:** AI Search Quality Mode
- **Phase:** BETA
- **Status:** ✅ 200

Enable the new AI Search Quality Experience

```json
{"boolean_val": {"value": true}}
```

### `ai_top_drivers`

- **Display name:** Predictive AI Functions
- **Phase:** BETA
- **Status:** ✅ 200

Enables all new predictive functions for analyzing tabular data in Databricks SQL.

```json
{"boolean_val": {"value": true}}
```

### `ai_top_drivers_ga`

- **Display name:** AI Top Drivers
- **Phase:** GA
- **Status:** ✅ 200

Enables the AI_TOP_DRIVERS SQL table-valued function on Databricks SQL and on Photon-enabled Databricks Runtime compute.

```json
{"boolean_val": {"value": true}}
```

### `ai_transcribe`

- **Display name:** Ai Transcribe
- **Phase:** BETA
- **Status:** ✅ 200

The ai_transcribe() function brings production-quality speech-to-text to SQL: given an audio file, it returns a timestamped transcript segmented by speaker, ready for search, analytics, and downstream LLM consumption.

```json
{"boolean_val": {"value": true}}
```

### `aibi_dash_embed_ws_acc_policy`

- **Display name:** AI/BI Dashboard Embedding Access Policy
- **Phase:** GA
- **Status:** ✅ 200

Controls whether AI/BI published dashboard embedding is enabled, conditionally enabled, or disabled at the workspace level.By default, this setting is conditionally enabled (ALLOW_APPROVED_DOMAINS).

```json
{"access_policy_type": "ACCESS_POLICY_TYPE_UNSPECIFIED"}
```

### `aibi_dash_embed_ws_apprvd_domains`

- **Display name:** AI/BI Dashboard Embedding Approved Domains
- **Phase:** GA
- **Status:** ✅ 200

Controls the list of domains approved to host the embedded AI/BI dashboards.The approved domains list can't be mutated when the current access policy is not set to ALLOW_APPROVED_DOMAINS.

```json
{"approved_domains": ["sample_string"]}
```

### `aibi_dashboard_dlmv_materialization`

- **Display name:** AI/BI Dashboard Materialization
- **Phase:** BETA
- **Status:** ✅ 200

Enables authors to materialize datasets for published AI/BI dashboards, with the goal of improving query performance and reducing costs.

```json
{"boolean_val": {"value": true}}
```

### `aibi_dashboard_relationships`

- **Display name:** AI/BI Dashboard Relationships
- **Phase:** GA
- **Status:** ✅ 200

Enable creating relationships (fka Semantic Models) inside AI/BI dashboards.

```json
{"boolean_val": {"value": true}}
```

### `air_h100_multinode`

- **Display name:** AI Runtime multi-node H100
- **Phase:** GA
- **Status:** ✅ 200

Enables users to use AI Runtime with Python APIs to submit remote distributed training workloads using single and multi-node H100 GPUs

```json
{"boolean_val": {"value": true}}
```

### `air_interactive`

- **Display name:** AI Runtime
- **Phase:** GA
- **Status:** ✅ 200

AI Runtime (f.k.a. Serverless GPU Compute) provides access to GPUs via serverless. Users can, within the environment panel, select an accelerator to run notebook workloads like model training and finetuning without having to provision or manage infrastructure, streamlining development and training of models.

```json
{"boolean_val": {"value": true}}
```

### `akamai_waf_connector`

- **Display name:** Lakeflow Connect for Akamai WAF
- **Phase:** BETA
- **Status:** ✅ 200

Ingest from Akamai WAF with a simple and efficient connector.

```json
{"boolean_val": {"value": true}}
```

### `alerts_v2`

- **Display name:** SQL Alerts V2
- **Phase:** GA
- **Status:** ✅ 200

The next generation of Databricks SQL Alerts - with a revamped user interface, a simplified data model, evaluation history, and improved API support.

```json
{"boolean_val": {"value": true}}
```

### `alertv2_genie_analysis`

- **Display name:** Alertv2 Genie Analysis
- **Phase:** BETA
- **Status:** ✅ 200

Start Genie Code analysis when alertV2 state transitions to triggered/error

```json
{"boolean_val": {"value": true}}
```

### `alertv2_job_task`

- **Display name:** Alert Job Task
- **Phase:** GA
- **Status:** ✅ 200

User can select Alert as a primary job task type.

```json
{"boolean_val": {"value": true}}
```

### `allowSpreadsheetWriteback`

- **Display name:** Allow spreadsheet writeback
- **Phase:** GA
- **Status:** ✅ 200

Enable or disable whether users can write data back to Databricks using the Excel and Google Sheets connectors.

```json
{"boolean_val": {"value": true}}
```

### `allowedAppsUserApiScopes`

- **Display name:** Restrict OAuth scopes for apps to selected values
- **Phase:** GA
- **Status:** ✅ 200

Restrict which OAuth scopes app developers can request when acting on behalf of users. Specify a list of allowed scopes, or use "*" to allow all supported scopes. An empty list effectively disables user authorization for apps.

```json
{"allowed_scopes": ["sample_string"]}
```

### `amplitude_connector`

- **Display name:** Lakeflow Connect for Amplitude
- **Phase:** BETA
- **Status:** ✅ 200

Ingest from Amplitude using a simple and efficient connector

```json
{"boolean_val": {"value": true}}
```

### `anaplan_connector`

- **Display name:** Lakeflow Connect for Anaplan
- **Phase:** BETA
- **Status:** ✅ 200

Ingest from Anaplan with a simple and efficient connector

```json
{"boolean_val": {"value": true}}
```

### `anomaly_detection_ws`

- **Display name:** Data quality monitoring with anomaly detection (workspace level)
- **Phase:** GA
- **Status:** ✅ 200

This feature allows you to be alerted on data quality anomalies (e.g. freshness, completeness) for your tables. By learning the behaviors of each table and intelligently setting thresholds, the feature allows you to easily alert on data quality incidents across all your important tables. Currently, the feature is limited to freshness monitoring and is a library you call in a notebook, but will soon also include completeness (row count) monitoring. The table health information will also be published in Unity Catalog so data consumers know if a table has an ongoing data quality incident.

```json
{"boolean_val": {"value": true}}
```

### `anthropic_connector`

- **Display name:** Lakeflow Connect for Anthropic
- **Phase:** BETA
- **Status:** ✅ 200

Ingest from Anthropic with a simple and efficient connector

```json
{"boolean_val": {"value": true}}
```

### `anysphere_connector`

- **Display name:** Lakeflow Connect for Anysphere Audit Logs
- **Phase:** BETA
- **Status:** ✅ 200

Ingest from Anysphere Audit Logs with a simple and efficient connector

```json
{"boolean_val": {"value": true}}
```

### `anysphere_org_connector`

- **Display name:** Lakeflow Connect for Anysphere Org
- **Phase:** BETA
- **Status:** ✅ 200

Ingest from Anysphere Org with a simple and efficient connector

```json
{"boolean_val": {"value": true}}
```

### `apps_otel`

- **Display name:** OpenTelemetry for Databricks Apps
- **Phase:** GA
- **Status:** ✅ 200

Enables observability features for Databricks Apps.

```json
{"boolean_val": {"value": true}}
```

### `apps_security_scan`

- **Display name:** Apps Security Scan
- **Phase:** BETA
- **Status:** ✅ 200

Enable security focused static code analysis for Databricks Apps. Findings are reported in the UI for each deployment.

```json
{"boolean_val": {"value": true}}
```

### `asana_connector`

- **Display name:** Lakeflow Connect for Asana
- **Phase:** BETA
- **Status:** ✅ 200

Ingest from Asana with a simple and efficient connector

```json
{"boolean_val": {"value": true}}
```

### `atlassian_audit_logs_connector`

- **Display name:** Lakeflow Connect for Atlassian Audit Logs
- **Phase:** BETA
- **Status:** ✅ 200

Ingest from Atlassian Audit Logs with a simple and efficient connector

```json
{"boolean_val": {"value": true}}
```

### `authoring_context`

- **Display name:** Focused notebook & file editor for Git folders
- **Phase:** PUBLIC_PREVIEW
- **Status:** ✅ 200

Similar to opening a folder in an IDE, you can now set the scope of the notebook and file editor to a specific Git folder. When the scope is set to a Git folder, the side panel displays that folder’s contents as an expandable tree, and the editor’s tab bar displays only the files, notebooks, and queries opened while the scope is set to that folder.

```json
{"boolean_val": {"value": true}}
```

### `auto_cdf`

- **Display name:** Auto-CDF (Change Data Feed)
- **Phase:** GA
- **Status:** ✅ 200

This preview enables a new Change Data Feed (CDF) mode that now allows Iceberg writers to write to the table. This new CDF can improve write-time performance, given that it computes the CDF at query time. It requires row tracking, but does not require (`delta.enableChangeDataFeed`) to be enabled on the table. It is available only for DBR version 17.3 and above, on DBR (Spark + DBSQL).

```json
{"boolean_val": {"value": true}}
```

### `automatic_cluster_update`

- **Display name:** Automatic cluster update
- **Phase:** GA
- **Status:** ✅ 200

Automatic cluster update ensures that all the clusters in a workspace are periodically updated to the latest host OS image and security updates. Account admins can schedule the maintenance window frequency, start date, and start time. Applies to classic compute (clusters, pools, classic SQL warehouses, legacy Model Serving); it does not apply to serverless compute. Enabling this feature adds the Enhanced Security and Compliance add-on and requires the Premium pricing tier.

```json
{"enabled": true,"can_toggle": true,"maintenance_window": {"week_day_based_schedule": {"frequency": "WEEK_DAY_FREQUENCY_UNSPECIFIED","day_of_week": "DAY_OF_WEEK_UNSPECIFIED","window_start_time": {"hours": 0,"minutes": 0}}},"enablement_details": {"unavailable_for_non_enterprise_tier": true,"unavailable_for_disabled_entitlement": true,"forced_for_compliance_mode": true},"restart_even_if_no_updates_available": true}
```

### `azure_devops_connector`

- **Display name:** Lakeflow Connect for Azure DevOps
- **Phase:** BETA
- **Status:** ✅ 200

Ingest from Azure DevOps with a simple and efficient connector

```json
{"boolean_val": {"value": true}}
```

### `bing_ads_connector`

- **Display name:** LakeFlow Connect for Microsoft/Bing Advertising
- **Phase:** BETA
- **Status:** ✅ 200

Ingest from Microsoft/Bing Advertising with a simple and efficient connector

```json
{"boolean_val": {"value": true}}
```

### `box_audit_logs_connector`

- **Display name:** Lakeflow Connect for Box Audit Logs
- **Phase:** BETA
- **Status:** ✅ 200

Ingest from Box Audit Logs with a simple and efficient connector

```json
{"boolean_val": {"value": true}}
```

### `can_view_cluster_permission`

- **Display name:** Can view compute permission
- **Phase:** GA
- **Status:** ✅ 200

Introduces a new can view compute permission level that allows viewing compute configuration and logs, but prevents attaching to compute to execute code

```json
{"boolean_val": {"value": true}}
```

### `celigo_connector`

- **Display name:** Lakeflow Connect for Celigo
- **Phase:** BETA
- **Status:** ✅ 200

Ingest from Celigo with a simple and efficient connector

```json
{"boolean_val": {"value": true}}
```

### `cld_to_volumes`

- **Display name:** Cluster Log Delivery to UC Volumes
- **Phase:** GA
- **Status:** ✅ 200

Allows users to configure a classic compute cluster’s cluster log delivery to a UC volume path through UI or API. Cluster logs for the Spark driver node, worker nodes and events will be delivered to the configured volume path.

```json
{"boolean_val": {"value": true}}
```

### `collaboration_platform_connectivity`

- **Display name:** Allowed collaboration platforms
- **Phase:** GA
- **Status:** ✅ 200

Controls which external collaboration platforms (Slack and/or Microsoft Teams) can connect to this workspace. Defaults to ALLOW_ALL.

```json
{"connectivity": "CONNECTIVITY_UNSPECIFIED"}
```

### `collaboration_platform_message_visibility`

- **Display name:** Allow public messages in collaboration platforms
- **Phase:** GA
- **Status:** ✅ 200

When enabled, users can choose whether responses from the Databricks app in Slack or Microsoft Teams are visible to the channel. When disabled, all responses are forced to be private to the requesting user.

```json
{"boolean_val": {"value": true}}
```

### `column_updates`

- **Display name:** Efficient Column Updates
- **Phase:** BETA
- **Status:** ✅ 200

Efficient Column Updates lets UPDATE statements on Delta tables write only the changed column values to separate files instead of rewriting unchanged columns, which makes adding and backfilling columns faster. It requires Unity Catalog managed tables with catalog commits, row tracking, deletion vectors, and column mapping in `id` mode, and is enabled per table with the `delta.enableColumnUpdates-preview` table property. Tables with the feature enabled can only be read and written on DBR 19 and above.

```json
{"boolean_val": {"value": true}}
```

### `compute_agent`

- **Display name:** Compute Agent
- **Phase:** BETA
- **Status:** ✅ 200

Compute Agent is an AI agent that migrates Databricks Jobs and notebooks from classic compute to serverless.

```json
{"boolean_val": {"value": true}}
```

### `conn_cdc_col_select`

- **Display name:** Lakeflow Connect Column Selection for Database Sources
- **Phase:** PUBLIC_PREVIEW
- **Status:** ✅ 200

Enable column selection for Lakeflow Connects SQL Server connector. Available only via API.

```json
{"boolean_val": {"value": true}}
```

### `corv_preserve_metadata`

- **Display name:** CREATE OR REPLACE VIEW preserves grants, tags and comments
- **Phase:** GA
- **Status:** ✅ 200

Try the upcoming default for CREATE OR REPLACE VIEW on Unity Catalog views. The view is updated in place and keeps its grants, tags and comments. Grants are dropped if a non-owner changes the view query. Use NOCOPY * to drop metadata. A replacement that removes a column with a governed tag fails; unset the tag first. Requires Databricks Runtime 19.8 or above, including serverless compute and SQL warehouses. Changes can take up to 30 minutes to apply; classic clusters must be restarted.

```json
{"boolean_val": {"value": true}}
```

### `cribl_connector`

- **Display name:** Lakeflow Connect for Cribl
- **Phase:** BETA
- **Status:** ✅ 200

Ingest from Cribl with a simple and efficient connector

```json
{"boolean_val": {"value": true}}
```

### `cstrike_connector`

- **Display name:** Lakeflow Connect for CrowdStrike
- **Phase:** BETA
- **Status:** ✅ 200

Ingest from CrowdStrike with a simple and efficient connector.

```json
{"boolean_val": {"value": true}}
```

### `custom_apps_preview`

- **Display name:** Databricks Apps
- **Phase:** GA
- **Status:** ✅ 200

Databricks Apps is the fastest way for data developers to build secure and governed apps for internal use.

```json
{"boolean_val": {"value": true}}
```

### `custom_llm_serving`

- **Display name:** Custom LLM Serving for Databricks Model Serving
- **Phase:** PUBLIC_PREVIEW
- **Status:** ✅ 200

Enable serving custom LLMs in model serving endpoints.

```json
{"boolean_val": {"value": true}}
```

### `customerApprovedWSLoginExpirationTime`

- **Display name:** Workspace access for Databricks personnel
- **Phase:** GA
- **Status:** ✅ 200

A specific time after which Databricks personnel may no longer log into your workspace. The time is formatted as `YYYY-MM-DDTHH:MM:SSZ`. You can completely disable access by setting it to a timestamp in the past, such as `1998-01-01T00:00:00.000Z`. Enable access indefinitely by using an empty string or the special value `indefinite`.

```json
{"string_val": {"value": "string"}}
```

### `customerlake_campaigns`

- **Display name:** CustomerLake Campaign Agents
- **Phase:** BETA
- **Status:** ✅ 200

Enables CustomerLake Campaign Agents.

```json
{"boolean_val": {"value": true}}
```

### `dabs_templates`

- **Display name:** Custom bundle templates in the workspace
- **Phase:** GA
- **Status:** ✅ 200

This preview enables admins to set up custom templates that users can use to get started with asset bundles directly in the Workspace. It allows CI/CD stakeholders to enforce best practices and standardized formats, helping users skip repetitive setup and launch projects faster.

```json
{"boolean_val": {"value": true}}
```

### `dabs_visual_edit`

- **Display name:** Visual authoring: UI <> YAML Sync for DABs in the Workspace
- **Phase:** PUBLIC_PREVIEW
- **Status:** ✅ 200

This preview enables users to edit resources (Jobs, Pipelines) in the UI and have YAML automatically sync when using Declarative Automation Bundles in the Workspace. Users can set up their resources for CI/CD without explicit knowledge of asset bundles.

```json
{"boolean_val": {"value": true}}
```

### `dashboard_ai_insights`

- **Display name:** Dashboard AI Insights
- **Phase:** BETA
- **Status:** ✅ 200

Get proactive AI insights in dashboards to help discover patterns, trends, and opportunities in your data.

```json
{"boolean_val": {"value": true}}
```

### `dashboard_genie_default_enabled`

- **Display name:** Dashboard Genie Default Enabled
- **Phase:** GA
- **Status:** ✅ 200

Controls the default Genie enablement for published dashboards based on workspace ring

```json
{"boolean_val": {"value": true}}
```

### `databricks_one`

- **Display name:** Databricks One
- **Phase:** GA
- **Status:** ✅ 200

Enables the Databricks One business user experience for Consumer entitled users in the Workspace.

```json
{"boolean_val": {"value": true}}
```

### `dataclassificationws`

- **Display name:** Data Classification
- **Phase:** GA
- **Status:** ✅ 200

This feature allows you to classify and review sensitive data across your entire catalog, powered by agents.

```json
{"boolean_val": {"value": true}}
```

### `datascience_agent`

- **Display name:** Genie Code
- **Phase:** GA
- **Status:** ✅ 200

Genie Code can automate multiple steps. From a single prompt, it can retrieve relevant assets, generate and run code, fix errors automatically, and visualize results. It can sample data and cell outputs to provide better results.

```json
{"boolean_val": {"value": true}}
```

### `dbsql_5xl_pro`

- **Display name:** 5XL PRO SQL Warehouse
- **Phase:** PUBLIC_PREVIEW
- **Status:** ✅ 200

Enable 5X-Large endpoint size for Pro SQL warehouses

```json
{"boolean_val": {"value": true}}
```

### `dbsql_5xl_serverless`

- **Display name:** 5XL Serverless SQL Warehouse
- **Phase:** PUBLIC_PREVIEW
- **Status:** ✅ 200

Enable 5X-Large endpoint size for Serverless SQL Warehouses

```json
{"boolean_val": {"value": true}}
```

### `dbt_cloud_task`

- **Display name:** dbt platform task
- **Phase:** BETA
- **Status:** ✅ 200

The dbt platform task lets you run your dbt platform jobs as part of existing databricks workflows

```json
{"boolean_val": {"value": true}}
```

### `dc_custom_tags`

- **Display name:** Extend Data Classification with Custom Classifiers
- **Phase:** BETA
- **Status:** ✅ 200

Automatically detect custom/business-specific tags beyond Data Classification’s supported set.

```json
{"boolean_val": {"value": true}}
```

### `dc_view_scanning`

- **Display name:** Data Classification View Scanning
- **Phase:** BETA
- **Status:** ✅ 200

Enable scanning views in Data Classification.

```json
{"boolean_val": {"value": true}}
```

### `decfloat_type`

- **Display name:** DECFLOAT data type
- **Phase:** BETA
- **Status:** ✅ 200

Enables the DECFLOAT(16) and DECFLOAT(34) SQL data types for decimal floating-point arithmetic and Delta table storage. Requires DBR 19.13 or later. Supported on SQL Warehouses, Serverless Generic Compute, Lakeflow Declarative Pipelines, and classic Dedicated and Standard compute. This Beta uses the decFloat-preview Delta table feature and has documented preview limitations.

```json
{"boolean_val": {"value": true}}
```

### `default_namespace_ws`

- **Display name:** Default Namespace
- **Phase:** GA
- **Status:** ✅ 200

The default namespace setting API allows users to configure the default namespace for a Databricks workspace.

```json
{"string_val": {"value": "string"}}
```

### `default_wh_setting`

- **Display name:** Default warehouse setting
- **Phase:** GA
- **Status:** ✅ 200

The default warehouse feature allows Databricks workspace admins to define a default SQL warehouse that is pre-selected for users across SQL authoring surfaces, including Catalog Explorer, SQL Editor, Dashboards, Alerts, and Genie. Users can optionally override this default to set a customer default warehouse for themselves.

```json
{"boolean_val": {"value": true}}
```

### `deployment_history`

- **Display name:** Deployment history
- **Phase:** BETA
- **Status:** ✅ 200

See who deployed which Declarative Automation Bundle (DAB), and when. Enabling this feature captures deployment metadata and exposes it as an auditable history through the Workspace UI and CLI

```json
{"boolean_val": {"value": true}}
```

### `destination_type_asana`

- **Display name:** Destination Type Asana
- **Phase:** BETA
- **Status:** ✅ 200

Gate the CRUD operations, UI and SendPath for the Asana destination in the notifications service. 

```json
{"boolean_val": {"value": true}}
```

### `destination_type_databricks_app_slack`

- **Display name:** Destination Type Databricks App Slack
- **Phase:** GA
- **Status:** ✅ 200

Send notifications to a Slack channel using the Databricks app—no webhook URL or bot token required. Just connect Slack and choose a channel.

```json
{"boolean_val": {"value": true}}
```

### `destination_type_databricks_app_teams`

- **Display name:** Destination Type Databricks App Teams
- **Phase:** GA
- **Status:** ✅ 200

Send notifications to a Teams channel using the Databricks app—no webhook URL or bot token required. Just connect Tenant and choose a channel.

```json
{"boolean_val": {"value": true}}
```

### `destination_type_generic_webhook_oauth`

- **Display name:** Destination Type Generic Webhook Oauth
- **Phase:** GA
- **Status:** ✅ 200

OAuth2 (client-credentials) authentication for generic webhook notification destinations.

```json
{"boolean_val": {"value": true}}
```

### `destination_type_service_now`

- **Display name:** Destination Type ServiceNow
- **Phase:** BETA
- **Status:** ✅ 200

Gate the NPS, UI and NMP for ServiceNow destination type in the notifications service.

```json
{"boolean_val": {"value": true}}
```

### `df_cache_serverless_gc`

- **Display name:** DataFrame caching on serverless compute
- **Phase:** PUBLIC_PREVIEW
- **Status:** ✅ 200

Use df.cache() and df.persist() on serverless compute to cache a DataFrame for the rest of the session. Requires serverless environment version 5 or above, or Databricks Connect 18.1.8 or above for Python and 18.1.5 or above for Scala.

```json
{"boolean_val": {"value": true}}
```

### `direct_cdc_connector`

- **Display name:** LakeFlow Connect for Direct Cdc Managed Ingestion Pipeline
- **Phase:** BETA
- **Status:** ✅ 200

Ingest from several databases instances for database connectors like SQL Server, Postgres, Oracle using Direct Cdc Managed Ingestion Pipeline.

```json
{"boolean_val": {"value": true}}
```

### `disable_legacy_access`

- **Display name:** Disable legacy access
- **Phase:** GA
- **Status:** ✅ 200

'Disabling legacy access' has the following impacts: 1. Disables direct access to Hive Metastores from the workspace (access through Hive Metastore federation is unaffected). 2. Disables fallback mode on external location access from the workspace. 3. Disables Databricks Runtime versions prior to 13.3LTS. Important: this setting cannot be enabled while the workspace default catalog is set to a legacy catalog (hive_metastore or spark_catalog). Change the default catalog to a Unity Catalog catalog first.

```json
{"boolean_val": {"value": true}}
```

### `disable_legacy_dbfs`

- **Display name:** Disable DBFS root and mounts
- **Phase:** GA
- **Status:** ✅ 200

Disabling legacy DBFS has the following two implications: 1. Access to DBFS root and DBFS mounts is disallowed (as well as the creation of new mounts). 2. Disables Databricks Runtime versions prior to 13.3LTS. When the setting is off, all DBFS functionality is enabled and no restrictions are imposed on Databricks Runtime versions. This setting can take up to 20 minutes to take effect and requires a manual restart of all-purpose compute clusters and SQL warehouses.

```json
{"boolean_val": {"value": true}}
```

### `discover_page`

- **Display name:** Discover Page
- **Phase:** GA
- **Status:** ✅ 200

Enables the Discover Page in the left nav and the search empty state for this workspace. The Discover Page is a curated, user-friendly interface that helps users find and understand their organizations most important UC and workspace assets. Note: The account-level Domain and Discover flag must also be enabled for the Discover Page to appear in the local workspace.

```json
{"boolean_val": {"value": true}}
```

### `domain_recommendations`

- **Display name:** Domain Recommendations
- **Phase:** GA
- **Status:** ✅ 200

Domains group related data and AI assets around a business area or use case. Genie-recommended domains on the Discover page are generated from patterns across your organization's assets and have not yet been reviewed or published by a curator.

```json
{"boolean_val": {"value": true}}
```

### `dqm_percent_null_v2`

- **Display name:** Experimental Data Quality Monitoring checks
- **Phase:** BETA
- **Status:** ✅ 200

Monitor anomalies in percent nulls and completeness slicing as part of Data Quality Monitoring

```json
{"boolean_val": {"value": true}}
```

### `ds_v2_join_pushdown`

- **Display name:** Join Pushdown for Federated Queries
- **Phase:** PUBLIC_PREVIEW
- **Status:** ✅ 200

Enables automatic pushdown of join operations to remote databases when executing federated queries through Lakehouse Federation. When enabled, Databricks pushes inner, left, and right joins between tables from the same JDBC datasource (Oracle, PostgreSQL, MySQL, SQL Server, Teradata) directly to the remote database engine, reducing data transfer and improving query performance. This feature is available on Databricks Runtime 17.2 and above.

```json
{"boolean_val": {"value": true}}
```

### `dynamics_connector`

- **Display name:** Lakeflow Connect for Dynamics 365
- **Phase:** GA
- **Status:** ✅ 200

Ingest Dynamics 365 data via Dataverse with a simple and efficient connector. Available via API or UI.

```json
{"boolean_val": {"value": true}}
```

### `embedded_genie`

- **Display name:** Embed Genie as an iframe
- **Phase:** GA
- **Status:** ✅ 200

This feature allows Genie space authors to embed Genie spaces into external applications. Users in the external application must have access to Databricks and the Genie space.

```json
{"boolean_val": {"value": true}}
```

### `enableAutoNodeTypeFlexibility`

- **Display name:** Enable auto flexible node types
- **Phase:** GA
- **Status:** ✅ 200

When enabled, clusters in this workspace may automatically launch on alternative node types when the requested node type is unavailable, improving launch reliability during capacity shortages.

```json
{"boolean_val": {"value": true}}
```

### `enableDatabricksAutologgingAdminConf`

- **Display name:** Databricks Autologging
- **Phase:** GA
- **Status:** ✅ 200

Enable or disable Databricks Autologging for this workspace. When enabled, ML model training runs executed interactively on clusters with supported versions of the Databricks Runtime for Machine Learning will automatically be logged to MLflow.

```json
{"boolean_val": {"value": true}}
```

### `enableDcs`

- **Display name:** Databricks Container Services
- **Phase:** GA
- **Status:** ✅ 200

Enables Databricks Container Services (DCS) for the workspace, which allows users to launch clusters that run user-provided Docker images.

```json
{"boolean_val": {"value": true}}
```

### `enableExportNotebook`

- **Display name:** Notebook exporting
- **Phase:** GA
- **Status:** ✅ 200

Controls whether users can export notebooks and files from the Workspace UI. By default, this setting is enabled.

```json
{"boolean_val": {"value": true}}
```

### `enableFileStoreEndpoint`

- **Display name:** FileStore endpoint
- **Phase:** GA
- **Status:** ✅ 200

Controls the legacy FileStore HTTP endpoint for downloading files from DBFS FileStore. The endpoint remains unavailable when legacy DBFS is disabled.

```json
{"boolean_val": {"value": true}}
```

### `enableGitProxy`

- **Display name:** Git proxy
- **Phase:** GA
- **Status:** ✅ 200

Do not set manually, use the Git Proxy enablement notebook and follow the process in the documentation.

```json
{"boolean_val": {"value": true}}
```

### `enableNotebookTableClipboard`

- **Display name:** Results table clipboard features
- **Phase:** GA
- **Status:** ✅ 200

Controls whether users can copy tabular data from results tables to the clipboard. By default, this setting is enabled.

```json
{"boolean_val": {"value": true}}
```

### `enableResultsDownloading`

- **Display name:** Notebook results download
- **Phase:** GA
- **Status:** ✅ 200

Controls whether users can download notebook results. By default, this setting is enabled.

```json
{"boolean_val": {"value": true}}
```

### `enableTokensConfig`

- **Display name:** Personal access tokens
- **Phase:** GA
- **Status:** ✅ 200

Controls whether users can create and use personal access tokens in the workspace.

```json
{"boolean_val": {"value": true}}
```

### `enableUploadDataUis`

- **Display name:** Upload data using the UI
- **Phase:** GA
- **Status:** ✅ 200

Controls whether users can upload data to the workspace using the UI. This setting does not control uploads to Unity Catalog volumes, which are governed by Unity Catalog permissions.

```json
{"boolean_val": {"value": true}}
```

### `enable_artifact_registry`

- **Display name:** Databricks Artifact Registry
- **Phase:** GA
- **Status:** ✅ 200

Enable Databricks Artifact Registry service

```json
{"boolean_val": {"value": true}}
```

### `enable_dcs_vnext`

- **Display name:** DCS-vNext
- **Phase:** BETA
- **Status:** ✅ 200

Enables custom containers on standard compute.

```json
{"boolean_val": {"value": true}}
```

### `enable_dlmv_aibi`

- **Display name:** Enable Dashboard Local Metric Views in AI/BI Dashboards
- **Phase:** GA
- **Status:** ✅ 200

Create Metric Views that are local to an Ai/BI dashboard. These Dashboard Local Metric Views are created as datasets.

```json
{"boolean_val": {"value": true}}
```

### `enable_genie_artifacts`

- **Display name:** Artifacts
- **Phase:** BETA
- **Status:** ✅ 200

Enables Artifacts, allowing users to create slides, dashboards, and custom artifacts within Genie One.

```json
{"boolean_val": {"value": true}}
```

### `enable_genie_web_search`

- **Display name:** Web search in Genie Code and Genie One
- **Phase:** GA
- **Status:** ✅ 200

Enables web search in Genie Code and Genie One using web search providers compliant with this workspace

```json
{"boolean_val": {"value": true}}
```

### `enable_github_webhook_app_deployments`

- **Display name:** Databricks Apps - Webhook-Triggered Deployments (GitHub, Azure DevOps)
- **Phase:** GA
- **Status:** ✅ 200

Automatically deploy apps when changes are pushed to a connected GitHub or Azure DevOps repository. Push events received via provider webhooks trigger app deployment workflows, removing the need for manual redeployment after code changes.

```json
{"boolean_val": {"value": true}}
```

### `enable_hscaling_apps`

- **Display name:** Apps Horizontal Scaling
- **Phase:** GA
- **Status:** ✅ 200

Enable horizontal scaling by specifying number of compute instances for your app.

```json
{"boolean_val": {"value": true}}
```

### `enable_lakeview_tags`

- **Display name:** Tagging support for workspace scoped assets
- **Phase:** GA
- **Status:** ✅ 200

Enable tags for new workspace scoped assets including lakeview dashboards and genie spaces. Users with edit level or above permissions can add and modify tags on the asset

```json
{"boolean_val": {"value": true}}
```

### `enable_obo_user_apps`

- **Display name:** Databricks Apps - On-Behalf-Of User Authorization
- **Phase:** GA
- **Status:** ✅ 200

Allows the Databricks App to act on behalf of the app user. This enhancement allows the app to honor the user's access permissions defined in Unity Catalog and in Databricks Workspace.

```json
{"boolean_val": {"value": true}}
```

### `enable_workspace_repo_configuration`

- **Display name:** Enable Workspace Repo Configuration for Databricks Apps
- **Phase:** GA
- **Status:** ✅ 200

Enables Databricks Apps to use workspace-level package repository configuration during app deployment, including workspace PyPI/NPM settings.

```json
{"boolean_val": {"value": true}}
```

### `enforceGitAppDeployments`

- **Display name:** Only allow app deployments from Git
- **Phase:** GA
- **Status:** ✅ 200

When enabled, apps in this workspace can only be deployed from Git.

```json
{"boolean_val": {"value": true}}
```

### `enforce_ai_gateway_v3_only`

- **Display name:** Enforce Unity Gateway
- **Phase:** GA
- **Status:** ✅ 200

Controls whether all foundation model access must go through Unity Gateway. When enabled, model access permissions, AI budgets, and security policies are centrally managed with Unity Gateway, and all foundation model traffic is required to pass through it. Legacy foundation model serving endpoints that bypass Unity Gateway reject traffic.

```json
{"boolean_val": {"value": true}}
```

### `envs_on_classic`

- **Display name:** Environments on Standard Compute
- **Phase:** PUBLIC_PREVIEW
- **Status:** ✅ 200

Unified dependency management experience across classic and serverless which results in increased stability and performance - DBR 19+

```json
{"boolean_val": {"value": true}}
```

### `excel_connector_flip`

- **Display name:** Excel Add-In
- **Phase:** GA
- **Status:** ✅ 200

Enable the Databricks Add-In for Excel to import data from Databricks into Excel

```json
{"boolean_val": {"value": true}}
```

### `excl_data_access`

- **Display name:** Role-based access control (RBAC)
- **Phase:** GA
- **Status:** ✅ 200

Role-based access control (RBAC) lets customers configure groups that behave like roles. You grant identities (e.g., users) permission to Assume a group instead of adding them as members. When a user assumes a group, the group's permissions fully replace the user's permissions, and Databricks authorizes all activity as the group. This lets customers model data isolation boundaries and exclusive access within a single workspace.

```json
{"boolean_val": {"value": true}}
```

### `exp_sp_token_notif`

- **Display name:** Expiring service principal access token notifications
- **Phase:** GA
- **Status:** ✅ 200

Enable automatic email notifications for service principal owned expiring personal access tokens. When enabled, this feature proactively monitors service principal access tokens in your workspace and sends email notifications to workspace admins before their tokens expire, helping prevent service disruptions and authentication failures.

```json
{"boolean_val": {"value": true}}
```

### `expanded_consumer_entitlement_policy_for_workspace`

- **Display name:** Expanded Consumer Entitlement Policy For Workspace
- **Phase:** BETA
- **Status:** ✅ 200

Consumer-entitled users can (1) read and write the workspace files they already have permission to, enabling richer analyses (such as forecasting) and new asset types (such as slides) in apps like Genie One; (2) run code on compute they have permission to use, including serverless compute, classic clusters, and SQL warehouses; and (3) create and edit Visual Data Prep assets. Access stays governed by existing permissions, including anything granted to the users group, which by default includes items in the /Shared folder.

```json
{"boolean_val": {"value": true}}
```

### `external_access_to_managed_delta`

- **Display name:** External Access to Unity Catalog Managed Delta Table
- **Phase:** GA
- **Status:** ✅ 200

External Access to Unity Catalog Managed Delta Tables lets external engines like Apache Spark, Apache Flink, DuckDB and other Delta clients securely create, read and write Unity Catalog-managed Delta tables using Databricks open APIs and short-lived, UC-governed credentials.

```json
{"boolean_val": {"value": true}}
```

### `external_access_to_views_via_irc`

- **Display name:** External Access to Views via Iceberg REST Catalog
- **Phase:** BETA
- **Status:** ✅ 200

Enable reads of Unity Catalog views built on Iceberg tables from external engines through the Iceberg REST Catalog API

```json
{"boolean_val": {"value": true}}
```

### `external_engine_fgac`

- **Display name:** Cross-engine ABAC
- **Phase:** GA
- **Status:** ✅ 200

This feature enables external clients to securely access tables in Databricks via UC Open APIs with attribute-based access controls (ABAC), row filters, and column masks enforced.

```json
{"boolean_val": {"value": true}}
```

### `feature_views_advanced_2`

- **Display name:** Feature Views Advanced Functionality
- **Phase:** BETA
- **Status:** ✅ 200

Enables advanced functionality for the Feature Views product such as purging feature entities.


```json
{"boolean_val": {"value": true}}
```

### `file_type`

- **Display name:** File type
- **Phase:** BETA
- **Status:** ✅ 200

Enable support for the FILE data type. Applies to DBR 18+ on all Compute and SQL Warehouse variants.

```json
{"boolean_val": {"value": true}}
```

### `filebrowser_tree`

- **Display name:** Tree view of the side panel file browser
- **Phase:** PUBLIC_PREVIEW
- **Status:** ✅ 200

The file browser in the editor’s side panel now supports a tree view, allowing you to expand multiple folders at once and quickly navigate between files across directories without backtracking.

```json
{"boolean_val": {"value": true}}
```

### `filesapi_on_rig`

- **Display name:** Files API V3 with Large File Upload Support
- **Phase:** GA
- **Status:** ✅ 200

Enables uploading files larger than 5 GB to Unity Catalog Volumes using Files API V3 multipart uploads.

```json
{"boolean_val": {"value": true}}
```

### `fine_grained_dml`

- **Display name:** Fine-Grained DML Privileges
- **Phase:** GA
- **Status:** ✅ 200

Enables the ability to grant individual, fine-grained DML privileges—specifically INSERT, UPDATE, and DELETE—on tables within Unity Catalog. These privileges serve as a least-privileged alternative to the broader MODIFY privilege, particularly when users should not be authorized to perform DDL operations, such as schema modifications.

```json
{"boolean_val": {"value": true}}
```

### `flows_in_uc`

- **Display name:** SDP Flows in Unity Catalog
- **Phase:** BETA
- **Status:** ✅ 200

View and explore SDP flows as Unity Catalog objects in Catalog Explorer.

```json
{"boolean_val": {"value": true}}
```

### `fmapi_qwen3_instruct`

- **Display name:** Enable Extended Models
- **Phase:** PUBLIC_PREVIEW
- **Status:** ✅ 200

This preview enables an extended family of models (e.g. Qwen) in model serving.

```json
{"boolean_val": {"value": true}}
```

### `for_each_task_values`

- **Display name:** For each task - Task values support
- **Phase:** BETA
- **Status:** ✅ 200

Allow users to set task values when using the For each task type and retrieve or reference all values from every iteration.

```json
{"boolean_val": {"value": true}}
```

### `fstore_decl_fw`

- **Display name:** Feature Views (Batch)
- **Phase:** GA
- **Status:** ✅ 200

Opt in to the new Feature Views for defining batch features in Databricks Feature Store. You can still use the legacy feature table pipelines alongside the new framework. Note: This preview currently supports batch features only; streaming features is available in a separate preview.

```json
{"boolean_val": {"value": true}}
```

### `fstore_decl_strm_fw`

- **Display name:** Feature Store Streaming Feature Views
- **Phase:** GA
- **Status:** ✅ 200

Enables streaming Feature Views in Databrick's Feature Store. 

```json
{"boolean_val": {"value": true}}
```

### `full_screen_genie_code`

- **Display name:** Full Page Genie Code
- **Phase:** GA
- **Status:** ✅ 200

The "Full Page" mode and toggle of Genie Code. When enabled, customers have an option to open Genie Code in a Full Page UI with assets that can be opened in soft tabs. 

```json
{"boolean_val": {"value": true}}
```

### `full_text_search_index`

- **Display name:** SQL: Full-Text Search Index for UC managed tables
- **Phase:** BETA
- **Status:** ✅ 200

Use the CREATE SEARCH INDEX SQL statement to create full-text search indexes on text columns of UC managed Delta Lake or Iceberg tables. The index accelerates SQL queries with selective, substring and word matching WHERE predicates.

```json
{"boolean_val": {"value": true}}
```

### `gdrive_connector`

- **Display name:** Lakeflow Connect for Google Drive
- **Phase:** GA
- **Status:** ✅ 200

Ingest from Google Drive with a simple and efficient connector. **Requires DBR 17.3+**

```json
{"boolean_val": {"value": true}}
```

### `generic_lfc`

- **Display name:** Lakeflow Connect Community Connectors
- **Phase:** BETA
- **Status:** ✅ 200

This feature enables a wide range of OSS connectors built on the Python Data Source API and SDP, covering sources beyond managed ingestion and enabling users to build custom connectors.

```json
{"boolean_val": {"value": true}}
```

### `genie_agent_api_v2`

- **Display name:** Genie Agent Api V2
- **Phase:** GA
- **Status:** ✅ 200

To enable Genie Agent API V2

```json
{"boolean_val": {"value": true}}
```

### `genie_agent_guided_setup`

- **Display name:** Genie Agent Guided Setup
- **Phase:** PUBLIC_PREVIEW
- **Status:** ✅ 200

Create a Genie space with an authoring agent that guides you through setup and curates its data and instructions.

```json
{"boolean_val": {"value": true}}
```

### `genie_agent_subagents`

- **Display name:** Genie Agent Subagents
- **Phase:** BETA
- **Status:** ✅ 200

Allow Genie Agents to attach other Genie Agents as subagents and delegate tasks to them during conversations.

```json
{"boolean_val": {"value": true}}
```

### `genie_agents_fastmode`

- **Display name:** Genie Agents Flash Mode
- **Phase:** GA
- **Status:** ✅ 200

A new fast, agentic Genie chat experience. Flash Mode uses a fast agentic workflow.

```json
{"boolean_val": {"value": true}}
```

### `genie_bi_migration`

- **Display name:** Import from External BI to AI/BI
- **Phase:** GA
- **Status:** ✅ 200

This preview allows users to import data models & dashboards from external BI tools as AI/BI Metric Views and Dashboards via Genie Code

```json
{"boolean_val": {"value": true}}
```

### `genie_chat_sharing`

- **Display name:** Genie Chat Sharing
- **Phase:** GA
- **Status:** ✅ 200

Share Genie space chats with space managers by default, and allow users to share their chats with others in the Databricks account.

```json
{"boolean_val": {"value": true}}
```

### `genie_code_automations`

- **Display name:** Genie Code Scheduled Tasks
- **Phase:** GA
- **Status:** ✅ 200

Run Genie Code agents automatically on a recurring schedule.

```json
{"boolean_val": {"value": true}}
```

### `genie_code_execution`

- **Display name:** Code execution in Genie One
- **Phase:** GA
- **Status:** ✅ 200

Allows Genie One to perform more complex work beyond SQL, including more advanced analyses and document types. Code runs on your behalf in a secure, isolated sandbox using your existing permissions, so Unity Catalog governance and data access controls continue to apply.

```json
{"boolean_val": {"value": true}}
```

### `genie_code_job_task`

- **Display name:** Genie Code Job Task
- **Phase:** GA
- **Status:** ✅ 200

Enables genie code as a task type in jobs.

```json
{"boolean_val": {"value": true}}
```

### `genie_code_tracing`

- **Display name:** Genie Code Tracing
- **Phase:** BETA
- **Status:** ✅ 200

Requires one-time setup by a metastore admin: go to AI Gateway > Govern > Traces > Set up tracing, select a catalog and schema, and save. When enabled with Unity Gateway, this preview collects Genie Code conversation traces in the metastore’s configured unified trace table. Metastore admins manage and share access using Unity Catalog permissions. Traces may include prompts, responses, tool inputs and outputs, and other data that metastore admins may not otherwise be able to access.

```json
{"boolean_val": {"value": true}}
```

### `genie_deep_research`

- **Display name:** Genie Agent
- **Phase:** GA
- **Status:** ✅ 200

The Genie Agent provides deeper data insights and answers complex business questions using multi-step reasoning and hypothesis investigation.

```json
{"boolean_val": {"value": true}}
```

### `genie_inspect_answer`

- **Display name:** Genie Answer Inspection
- **Phase:** PUBLIC_PREVIEW
- **Status:** ✅ 200

Advanced technique that reviews initial SQL answers and makes improvements in standard Genie

```json
{"boolean_val": {"value": true}}
```

### `genie_one_api`

- **Display name:** Genie One API
- **Phase:** BETA
- **Status:** ✅ 200

Use Genie One programmatically through APIs to create responses and manage conversations.

```json
{"boolean_val": {"value": true}}
```

### `genie_one_file_upload`

- **Display name:** Genie One File Upload
- **Phase:** GA
- **Status:** ✅ 200

Enable Genie One users to upload files to their chats.

```json
{"boolean_val": {"value": true}}
```

### `genie_one_mcp`

- **Display name:** Genie One Mcp
- **Phase:** GA
- **Status:** ✅ 200

Connect MCP-compatible applications to Genie One so users can ask questions about their data in natural language. Existing Databricks permissions continue to apply.

```json
{"boolean_val": {"value": true}}
```

### `genie_one_user_memory`

- **Display name:** Genie One Memory
- **Phase:** GA
- **Status:** ✅ 200

When enabled, Genie remembers context across conversations and can save, view, and delete memories to personalize its responses. Memories are not shared across users.

```json
{"boolean_val": {"value": true}}
```

### `genie_ontology_snippets`

- **Display name:** Genie Ontology snippets
- **Phase:** GA
- **Status:** ✅ 200

The Genie Ontology automatically generates and maintains a map of your data and business, extracting and refreshing ontology snippets from tables, queries, dashboards, and other sources. When you ask a question, Genie finds the most relevant permission-gated snippets to improve accuracy, latency, and explainability.

```json
{"boolean_val": {"value": true}}
```

### `genie_spaces_agentic_api`

- **Display name:** Agent Mode APIs for Genie Agents
- **Phase:** GA
- **Status:** ✅ 200

APIs let you run Agent mode programmatically instead of through the Databricks UI for Genie Agents

```json
{"boolean_val": {"value": true}}
```

### `genie_tracing`

- **Display name:** Genie One Tracing
- **Phase:** BETA
- **Status:** ✅ 200

Requires one-time setup by a metastore admin: go to AI Gateway > Govern > Traces > Set up tracing, select a catalog and schema, and save. When enabled with Unity Gateway, this preview collects Genie One conversation traces in the metastore’s configured unified trace table. Metastore admins manage and share access using Unity Catalog permissions. Traces may include prompts, responses, tool inputs and outputs, and other data that metastore admins may not otherwise be able to access.

```json
{"boolean_val": {"value": true}}
```

### `genie_uc_skills`

- **Display name:** Unity Gateway skills in Genie
- **Phase:** BETA
- **Status:** ✅ 200

Allows users to create a skill in Genie and publish it to Unity Catalog so that they can share it with teammates. Skill creators must have USE_CATALOG, USE_SCHEMA and CREATE_VOLUME permissions; skill recipients must have USE_CATALOG, USE_SCHEMA and READ_VOLUME permissions.

```json
{"boolean_val": {"value": true}}
```

### `genie_unstructured_files_in_deepresearch_mode`

- **Display name:** Upload Local PDFs to Genie Agents
- **Phase:** GA
- **Status:** ✅ 200

Enables users to upload local PDFs as conversation-level context in Agent mode

```json
{"boolean_val": {"value": true}}
```

### `gitProxyClusterId`

- **Display name:** Git proxy cluster ID
- **Phase:** GA
- **Status:** ✅ 200

Workspace admin setting that stores the ID of the cluster used as the Git proxy for the workspace.

```json
{"string_val": {"value": "string"}}
```

### `github_connector`

- **Display name:** Lakeflow Connect for Github
- **Phase:** BETA
- **Status:** ✅ 200

Ingest from Github with a simple and efficient connector.

```json
{"boolean_val": {"value": true}}
```

### `gitlab_connector`

- **Display name:** Lakeflow Connect for GitLab
- **Phase:** BETA
- **Status:** ✅ 200

Ingest from GitLab using a simple and efficient connector

```json
{"boolean_val": {"value": true}}
```

### `gmail_connector`

- **Display name:** Lakeflow Connect for Gmail
- **Phase:** BETA
- **Status:** ✅ 200

Ingest from Gmail with a simple and efficient connector

```json
{"boolean_val": {"value": true}}
```

### `google_ads_connector`

- **Display name:** Lakeflow Connect for Google Ads
- **Phase:** BETA
- **Status:** ✅ 200

Ingest from Google Ads with a simple and efficient connector.

```json
{"boolean_val": {"value": true}}
```

### `google_analytics_aggregated_connector`

- **Display name:** Lakeflow Connect for Google Analytics Aggregated
- **Phase:** BETA
- **Status:** ✅ 200

Ingest aggregated Google Analytics 4 reports with a simple and efficient connector

```json
{"boolean_val": {"value": true}}
```

### `google_search_console_connector`

- **Display name:** Lakeflow Connect for Google Search Console
- **Phase:** BETA
- **Status:** ✅ 200

Ingest from Google Search Console using a simple and efficient connector.

```json
{"boolean_val": {"value": true}}
```

### `google_workspace_connector`

- **Display name:** Lakeflow Connect for Google Workspace
- **Phase:** BETA
- **Status:** ✅ 200

Ingest from Google Workspace with a simple and efficient connector

```json
{"boolean_val": {"value": true}}
```

### `governed_vibe_coding`

- **Display name:** Governed agentic app-building
- **Phase:** BETA
- **Status:** ✅ 200

Governed agentic app-building is gated access to Genie App Builder, App Spaces and Serverless Micro Apps.

```json
{"boolean_val": {"value": true}}
```

### `hspot_mktg_connector`

- **Display name:** Lakeflow Connect for HubSpot
- **Phase:** GA
- **Status:** ✅ 200

Ingest from HubSpot with a simple and efficient connector.

```json
{"boolean_val": {"value": true}}
```

### `hubspot_connector_crm_objects`

- **Display name:** Hubspot Connector CRM Hub Objects
- **Phase:** BETA
- **Status:** ✅ 200

Whether the objects from the HubSpot's CRM Hub are supported for ingestion via the HubSpot connector

```json
{"boolean_val": {"value": true}}
```

### `icebergv3`

- **Display name:** Iceberg V3
- **Phase:** GA
- **Status:** ✅ 200

Iceberg V3 adds performance and feature capabilities to Delta UniForm and Managed Iceberg tables. These features include deletion vectors for efficient row-level deletes, row lineage for incremental processing, and the Variant data type for semi-structured data.

```json
{"boolean_val": {"value": true}}
```

### `integrated_cdc_mysql_connector`

- **Display name:** LakeFlow Connect for Integrated Cdc MySQL Connector
- **Phase:** GA
- **Status:** ✅ 200

Ingest from MySQL databases using Integrated Cdc Managed Ingestion Pipeline.

```json
{"boolean_val": {"value": true}}
```

### `integrated_cdc_oracle_connector`

- **Display name:** LakeFlow Connect for Integrated Cdc Oracle Connector
- **Phase:** BETA
- **Status:** ✅ 200

Ingest from Oracle databases using Integrated Cdc Managed Ingestion Pipeline.

```json
{"boolean_val": {"value": true}}
```

### `integrated_cdc_postgres_connector`

- **Display name:** LakeFlow Connect for Integrated Cdc Postgres Connector
- **Phase:** BETA
- **Status:** ✅ 200

Ingest from Postgres databases using Integrated Cdc Managed Ingestion Pipeline.

```json
{"boolean_val": {"value": true}}
```

### `ip_functions`

- **Display name:** Ip Functions
- **Phase:** GA
- **Status:** ✅ 200

Ip Functions feature preview enables built-in functions for working with IP addresses and CIDR blocks. Requires DBR 18.2 or later.

```json
{"boolean_val": {"value": true}}
```

### `irc_tag_exchange`

- **Display name:** Tag Exchange via Iceberg REST Catalog
- **Phase:** BETA
- **Status:** ✅ 200

Return Unity Catalog tags as in the Iceberg REST catalog LoadTableResponse "labels" field

```json
{"boolean_val": {"value": true}}
```

### `jdbc_connector`

- **Display name:** Custom JDBC on UC Compute
- **Phase:** GA
- **Status:** ✅ 200

This feature enables users to connect to data sources using a custom JDBC driver through the Spark Data Source API. The new UC Connection of type JDBC, runs a user-provided JDBC driver powered by Lakeguard isolation on UC-supported compute: serverless, standard, and dedicated clusters with DBR 18.1 or higher.

```json
{"boolean_val": {"value": true}}
```

### `jdbc_oauth_m2m_connector`

- **Display name:** OAuth M2M Support for Custom JDBC on UC Compute
- **Phase:** GA
- **Status:** ✅ 200

This feature enables users to connect to data sources using a custom JDBC driver through the Spark Data Source API. The new Unity Catalog (UC) Connection of type JDBC utilizes OAuth M2M authentication and runs a user-provided JDBC driver powered by Lakeguard isolation on UC-supported compute: serverless, standard, and dedicated clusters with Databricks Runtime (DBR) 18.1 or higher.

```json
{"boolean_val": {"value": true}}
```

### `jira_connector`

- **Display name:** Lakeflow Connect for Jira
- **Phase:** BETA
- **Status:** ✅ 200

Ingest Jira data with a simple and efficient connector. Available via API for both Jira Cloud and on premise instances.

```json
{"boolean_val": {"value": true}}
```

### `job_cluster_default_auto_data_security_mode`

- **Display name:** Job cluster default auto data security mode
- **Phase:** GA
- **Status:** ✅ 200

When enabled, job clusters default to AUTO data security mode.

```json
{"boolean_val": {"value": true}}
```

### `job_completion_triggers`

- **Display name:** Job Completion Triggers
- **Phase:** BETA
- **Status:** ✅ 200

Enables downstream jobs to run automatically when configured upstream jobs complete with the selected status.

```json
{"boolean_val": {"value": true}}
```

### `jobs_disabled_tasks`

- **Display name:** Disabled tasks in Lakeflow Jobs
- **Phase:** GA
- **Status:** ✅ 200

Be able to disable tasks in Lakeflow Jobs. By disabling a task, Lakeflow Jobs will not run that task in subsequent runs until you re-enable it.

```json
{"boolean_val": {"value": true}}
```

### `jobs_serverless_managed_base_environments`

- **Display name:** Serverless workspace base environment support in Jobs
- **Phase:** BETA
- **Status:** ✅ 200

Enable serverless workspace base environment support for Notebook, Python Script, and Wheel tasks in Jobs

```json
{"boolean_val": {"value": true}}
```

### `kafka_connector`

- **Display name:** Lakeflow Connect for Kafka
- **Phase:** BETA
- **Status:** ✅ 200

Ingest from Apache Kafka with a simple and efficient streaming connector.

```json
{"boolean_val": {"value": true}}
```

### `lakebase_accel_sync`

- **Display name:** LTAP Direct Writes
- **Phase:** GA
- **Status:** ✅ 200

Bulk writes data directly to Lakebase storage to power faster synced table loads and refreshes.

```json
{"boolean_val": {"value": true}}
```

### `lakebase_cdf`

- **Display name:** Lakebase CDF
- **Phase:** PUBLIC_PREVIEW
- **Status:** ✅ 200

Lakebase-native export of the Postgres Change Data Feed to Delta tables. Supports scale to zero with Lakebase Autoscaling.

```json
{"boolean_val": {"value": true}}
```

### `lakebase_insights`

- **Display name:** Lakebase Insights
- **Phase:** BETA
- **Status:** ✅ 200

AI-generated insights that review your Lakebase telemetry on a schedule or on demand and surface a diagnosed issue with a recommended fix. Newly created Insights read telemetry from the Lakebase tables in system catalog, turning this Preview on automatically configures telemetry capture to system catalog. Existing configurations created prior to September 16, 2026 can still query a customer-configured destination.

```json
{"boolean_val": {"value": true}}
```

### `lakebase_neoreyden`

- **Display name:** Lakehouse//RT for Lakebase
- **Phase:** BETA
- **Status:** ✅ 200

Allow Lakehouse//RT to query Lakebase data directly, delivering instant, transactionally consistent analytical queries on operational Postgres data without impacting your OLTP performance.

```json
{"boolean_val": {"value": true}}
```

### `lakebase_otel_integration`

- **Display name:** Lakebase OpenTelemetry Integration
- **Phase:** BETA
- **Status:** ✅ 200

Enables OpenTelemetry integration for Lakebase, allowing export of telemetry data to external observability platforms.

```json
{"boolean_val": {"value": true}}
```

### `lakebase_search`

- **Display name:** Lakebase Search
- **Phase:** GA
- **Status:** ✅ 200

This preview introduces scalable vector search and native BM-25 fulltext search to Lakebase.

```json
{"boolean_val": {"value": true}}
```

### `lakebase_system_table_o11y`

- **Display name:** Lakebase Observability in System Tables
- **Phase:** BETA
- **Status:** ✅ 200

Captures Lakebase telemetry into Databricks system tables — starting with advanced Postgres signals: query statistics, execution plans, wait events, active session history, schema-change history, and database and compute health. No configuration; telemetry is captured automatically and is available to users with access to the system catalog.

```json
{"boolean_val": {"value": true}}
```

### `lakebridge`

- **Display name:** Agentic Converter in Genie Code
- **Phase:** GA
- **Status:** ✅ 200

Enable the Agentic Converter in Genie Code to migrate workloads from third party data warehouses to Databricks. The converter uses Genie Code, Databricks' AI coding agent, to translate proprietary code to open ANSI SQL. Currently, it supports T-SQL, Snowflake, Redshift, Oracle, BigQuery, and Teradata. Genie Code must be enabled in your workspace to enroll in the Agentic Converter Beta.

```json
{"boolean_val": {"value": true}}
```

### `lakeflow_assets_in_workspace`

- **Display name:** Jobs & Pipelines in folders
- **Phase:** BETA
- **Status:** ✅ 200

Allows the creation and management of jobs and pipelines in the workspace folders.

```json
{"boolean_val": {"value": true}}
```

### `lakeflow_new_jobs_ui`

- **Display name:** Lakeflow Jobs UI
- **Phase:** GA
- **Status:** ✅ 200

The new Lakeflow Jobs UI features a streamlined layout, redesigned task palette, and a cleaner empty state canvas for a faster, more focused experience. To enable it, open any job and switch on the toggle on the top of the page, you can opt-out at any time

```json
{"boolean_val": {"value": true}}
```

### `lakeflow_qbc`

- **Display name:** Lakeflow Connect Query Based Connectors
- **Phase:** GA
- **Status:** ✅ 200

Enable Lakeflow Connect query based connectors to ingest from Lakehouse federation sources.

```json
{"boolean_val": {"value": true}}
```

### `lakeflow_runs_list`

- **Display name:** Unified Runs List
- **Phase:** GA
- **Status:** ✅ 200

You can now view all of your Jobs and Pipeline executions in the updated Runs list. Track all of your pipeline executions in one place and filter by status, time, run-as user, and error codes in real time. Spot trends using the visualization and summary of the current top five error codes.

```json
{"boolean_val": {"value": true}}
```

### `lakehouse_replay`

- **Display name:** Lakehouse Replay
- **Phase:** PUBLIC_PREVIEW
- **Status:** ✅ 200

Databricks automatically replays read‑only serverless workloads in a safe shadow environment so regressions are detected and fixed before they impact production workloads.

```json
{"boolean_val": {"value": true}}
```

### `lakewatch`

- **Display name:** Lakewatch
- **Phase:** BETA
- **Status:** ✅ 200

Enable Lakewatch security and event management in the app switcher for this workspace.

```json
{"boolean_val": {"value": true}}
```

### `lf_continuous_unif`

- **Display name:** Continuous Declarative Pipelines: Standard mode and improved notifications
- **Phase:** GA
- **Status:** ✅ 200

Allows users to run their continuous Lakeflow Spark Declarative Pipelines in Standard mode and provides improved notification options by scheduling continuous pipelines using Lakeflow Jobs. This preview deprecates the existing Pipeline mode setting in favor of the existing configuration options available in Lakeflow Jobs.

```json
{"boolean_val": {"value": true}}
```

### `lf_pipelines_auth`

- **Display name:** Lakeflow Pipelines Editor
- **Phase:** GA
- **Status:** ✅ 200

Purpose-built IDE for declarative data pipelines. Designed to support everything you need for building pipelines in one place: code-first authoring, folder-based organization, selective execution, data previews, and pipeline graphs. Integrated with the Databricks Platform, supporting version control, code reviews, and scheduling.

```json
{"boolean_val": {"value": true}}
```

### `linkedin_ads_connector`

- **Display name:** Lakeflow Connect for Linkedin Ads 
- **Phase:** BETA
- **Status:** ✅ 200

Ingest from Linkedin Ads with a simple and efficient connector

```json
{"boolean_val": {"value": true}}
```

### `llm_proxy_partner_powered`

- **Display name:** Partner-powered AI features
- **Phase:** GA
- **Status:** ✅ 200

Determines if partner powered models are enabled or not. This setting is available at both account and workspace level

```json
{"boolean_val": {"value": true}}
```

### `m365_alogs_connector`

- **Display name:** Lakeflow Connect for Microsoft 365 Unified Audit Logs
- **Phase:** BETA
- **Status:** ✅ 200

Ingest from Microsoft 365 Unified Audit Logs with a simple and efficient connector.

```json
{"boolean_val": {"value": true}}
```

### `managed_mcp_servers`

- **Display name:** Managed MCP Servers
- **Phase:** PUBLIC_PREVIEW
- **Status:** ✅ 200

Databricks managed MCP (Model Context Protocol) servers enable your AI agents to access data and tools governed in Databricks, with data governance and permissions enforced out of the box

```json
{"boolean_val": {"value": true}}
```

### `marketo_connector`

- **Display name:** Lakeflow Connect for Marketo
- **Phase:** BETA
- **Status:** ✅ 200

Ingest from Marketo with a simple and efficient connector

```json
{"boolean_val": {"value": true}}
```

### `marketplace_app_install`

- **Display name:** Marketplace - Install Databricks Apps
- **Phase:** PUBLIC_PREVIEW
- **Status:** ✅ 200

Allow workspace admins to install databricks apps from Databricks Marketplace.

```json
{"boolean_val": {"value": true}}
```

### `match_recognize`

- **Display name:** Match Recognize
- **Phase:** PUBLIC_PREVIEW
- **Status:** ✅ 200

MATCH_RECOGNIZE lets you find patterns across ordered rows directly in SQL—defining a sequence of conditions and matching them the way a regular expression matches characters in a string. Instead of writing complex self-joins, window functions, or procedural code, you partition and order your data, define named row patterns, and return per-match or per-row results in a single, readable query.

```json
{"boolean_val": {"value": true}}
```

### `math_in_parameters`

- **Display name:** Math in Parameters – Expression support in job parameters
- **Phase:** BETA
- **Status:** ✅ 200

Allow users to do basic arithmetic and date manipulation, combined with dynamic value references, without having to push such logic to their tasks. 

```json
{"boolean_val": {"value": true}}
```

### `mcp_tools_in_genie_agents`

- **Display name:** MCP tools in Genie Agents
- **Phase:** GA
- **Status:** ✅ 200

 Allow Genie Agents to use Databricks-managed MCP connectors to third-party services (Google Drive, Gmail, Google Calendar, Microsoft 365/SharePoint, Atlassian, GitHub, Slack, Glean) during conversations.

```json
{"boolean_val": {"value": true}}
```

### `meta_ads_connector`

- **Display name:** Lakeflow Connect for Meta Ads
- **Phase:** BETA
- **Status:** ✅ 200

Ingest Meta Ads data with a simple and efficient connector.

```json
{"boolean_val": {"value": true}}
```

### `metadata_automations`

- **Display name:** Tag Automations
- **Phase:** BETA
- **Status:** ✅ 200

Enables admins to automate tag assignment and removal on UC tables and volumes at scale. Admins write their business tagging rules in natural language and apply it to a catalog or selected schemas. Supports UC permission guardrails, dry run review, and post-run observability.

```json
{"boolean_val": {"value": true}}
```

### `microsoft_entra_id`

- **Display name:** Lakeflow Connect for Microsoft Entra ID
- **Phase:** BETA
- **Status:** ✅ 200

Ingest from Microsoft Entra ID using a simple and efficient connector

```json
{"boolean_val": {"value": true}}
```

### `migration_for_integrated_cdc_mysql_connector`

- **Display name:** Migration For Integrated Cdc Mysql Connector
- **Phase:** BETA
- **Status:** ✅ 200

Enable the migration of an existing pipeline running in dual pipeline mode (Ingestion Gateway + Managed Ingestion) to an Integrated CDC connector via APIs. Application to MySQL Sources only. 

```json
{"boolean_val": {"value": true}}
```

### `migration_for_integrated_cdc_oracle_connector`

- **Display name:** Migration For Integrated Cdc Oracle Connector
- **Phase:** BETA
- **Status:** ✅ 200

Enable the migration of an existing pipeline running in dual pipeline mode (Ingestion Gateway + Managed Ingestion) to an Integrated CDC connector via APIs. Application to Oracle Sources only. 

```json
{"boolean_val": {"value": true}}
```

### `migration_for_integrated_cdc_postgres_connector`

- **Display name:** Migration For Integrated Cdc Postgres Connector
- **Phase:** BETA
- **Status:** ✅ 200

Enable the migration of an existing pipeline running in dual pipeline mode (Ingestion Gateway + Managed Ingestion) to an Integrated CDC connector via APIs. Application to Postgres Sources only. 

```json
{"boolean_val": {"value": true}}
```

### `migration_for_integrated_cdc_sql_server_connector`

- **Display name:** Migration For Integrated Cdc Sql Server Connector
- **Phase:** BETA
- **Status:** ✅ 200

Enable the migration of an existing pipeline running in dual pipeline mode (Ingestion Gateway + Managed Ingestion) to an Integrated CDC connector via APIs. Application to SQL Server Sources only. 

```json
{"boolean_val": {"value": true}}
```

### `mlflowModelRegistryEmailNotificationsEnabled`

- **Display name:** MLflow model registry email notifications
- **Phase:** GA
- **Status:** ✅ 200

Boolean toggle enabling MLflow Model Registry email notifications on model version actions (creation, comment, state transition).

```json
{"boolean_val": {"value": true}}
```

### `mlflow_experiment_issues_tab`

- **Display name:** MLflow Issue Detection
- **Phase:** BETA
- **Status:** ✅ 200

This controls the feature for the MLflow Issue Detection in the MLflow experiment page.

```json
{"boolean_val": {"value": true}}
```

### `mlflow_logged_models`

- **Display name:** Models in Unity Catalog: Deployment Jobs
- **Phase:** GA
- **Status:** ✅ 200

Deployment jobs allow you to manage the model lifecycle by automating tasks like evaluation, approval, and deployment whenever a new model version is created, integrating seamlessly with Unity Catalog models and Databricks Jobs. These jobs simplify the setup of model deployment pipelines, incorporate human-in-the-loop approvals, and provide governed workflows with clear visibility into progress and historical context for each model version.

```json
{"boolean_val": {"value": true}}
```

### `mlflow_managed_compute`

- **Display name:** Managed Warehouse for MLflow
- **Phase:** PUBLIC_PREVIEW
- **Status:** ✅ 200

Enables the use of a Databricks-managed real-time warehouse in MLflow along with a serverless compute fallback.

```json
{"boolean_val": {"value": true}}
```

### `mlflow_review_queues`

- **Display name:** MLflow Review Queues
- **Phase:** BETA
- **Status:** ✅ 200

Routes MLflow traces and evaluation dataset records to reviewers and collects structured human feedback on quality through a shared review queue.

```json
{"boolean_val": {"value": true}}
```

### `model_triggers`

- **Display name:** Model update job triggers
- **Phase:** BETA
- **Status:** ✅ 200

Model update job triggers are a new type of job trigger that responds to UC model metadata events, such as a new model is created, or a new model version is created, or a model alias is set on a model version. Model update job triggers allow arbitrary jobs to be triggered based on the occurence of these events at varying scopes, including events happening under a specific model, a specific schema, or the whole metastore.

```json
{"boolean_val": {"value": true}}
```

### `monday_com_connector`

- **Display name:** Lakeflow Connect for Monday.com
- **Phase:** BETA
- **Status:** ✅ 200

Ingest from Monday.com with a simple and efficient connector

```json
{"boolean_val": {"value": true}}
```

### `ms_graph_logs_connector`

- **Display name:** Lakeflow Connect for Microsoft Graph Logs
- **Phase:** BETA
- **Status:** ✅ 200

Ingest from Microsoft Graph Logs with a simple and efficient connector

```json
{"boolean_val": {"value": true}}
```

### `multiple_git_creds`

- **Display name:** Multiple Git Credentials
- **Phase:** GA
- **Status:** ✅ 200

Ability to create and use multiple Git credentials per user for Git folders

```json
{"boolean_val": {"value": true}}
```

### `multiple_triggers`

- **Display name:** Multiple Triggers
- **Phase:** GA
- **Status:** ✅ 200

Enable Databricks Jobs to support multiple triggers per job.

```json
{"boolean_val": {"value": true}}
```

### `netskope_logs_connector`

- **Display name:** Lakeflow Connect for Netskope Logs
- **Phase:** BETA
- **Status:** ✅ 200

Ingest Netskope Logs with a simple and efficient connector

```json
{"boolean_val": {"value": true}}
```

### `netsuite_connector`

- **Display name:** Lakeflow Connect for Netsuite
- **Phase:** GA
- **Status:** ✅ 200

Ingest NetSuite data with a simple and efficient connector. Available via API only.

```json
{"boolean_val": {"value": true}}
```

### `new_policy_form`

- **Display name:** New compute policy form
- **Phase:** GA
- **Status:** ✅ 200

This preview enables a new and improved user interface for creating, editing and viewing compute policies. Non-admin users are now able to view compute policies they are assigned to.

```json
{"boolean_val": {"value": true}}
```

### `notebooks`

- **Display name:** Migration Projects Experimental Features
- **Phase:** BETA
- **Status:** ✅ 200

Experimental features in migration projects: PySpark targets for SQL-based sources, analysis and lineage for legacy source code, and Informatica PowerCenter as an ETL source.

```json
{"boolean_val": {"value": true}}
```

### `notion_connector`

- **Display name:** Lakeflow Connect for Notion
- **Phase:** BETA
- **Status:** ✅ 200

Ingest from Notion with a simple and efficient connector

```json
{"boolean_val": {"value": true}}
```

### `object_metadata_column`

- **Display name:** Object Metadata Column
- **Phase:** PUBLIC_PREVIEW
- **Status:** ✅ 200

Introduces the _object_metadata hidden column that exposes cloud object-level properties for each file read by a file-based data source.

```json
{"boolean_val": {"value": true}}
```

### `okta_connector`

- **Display name:** Lakeflow Connect for Okta
- **Phase:** BETA
- **Status:** ✅ 200

Ingest from Okta with a simple and efficient connector

```json
{"boolean_val": {"value": true}}
```

### `okta_slogs_connector`

- **Display name:** Lakeflow Connect for Okta System Logs
- **Phase:** BETA
- **Status:** ✅ 200

Ingest from Okta System Logs with a simple and efficient connector.

```json
{"boolean_val": {"value": true}}
```

### `oltp_database`

- **Display name:** Lakebase Postgres
- **Phase:** GA
- **Status:** ✅ 200

A new Postgres compute type built for low-latency reads and writes. Autoscaling offers autoscaling compute, branching, instance restore, and more, while Provisioned provides high availability (HA) and integration with Databricks Apps.

```json
{"boolean_val": {"value": true}}
```

### `omnigents`

- **Display name:** Omnigent
- **Phase:** BETA
- **Status:** ✅ 200

Gates the Omnigent product.

```json
{"boolean_val": {"value": true}}
```

### `one_chat`

- **Display name:** New chat experience in Genie
- **Phase:** GA
- **Status:** ✅ 200

Chat with Databricks agents and third-party data sources from a single conversation in Genie, governed by Unity Catalog.

```json
{"boolean_val": {"value": true}}
```

### `onedrive_connector`

- **Display name:** Lakeflow Connect for OneDrive For Business
- **Phase:** BETA
- **Status:** ✅ 200

Ingest from OneDrive for Business with a simple and efficient connector. **Requires DBR 19.1+**

```json
{"boolean_val": {"value": true}}
```

### `openai_connector`

- **Display name:** Lakeflow Connect for OpenAI 
- **Phase:** BETA
- **Status:** ✅ 200

Ingest from OpenAI with a simple and efficient connector

```json
{"boolean_val": {"value": true}}
```

### `operationalEmailCustomRecipient`

- **Display name:** Operational emails
- **Phase:** GA
- **Status:** ✅ 200

Additional recipient for this workspace's operational emails. When set, Databricks delivers these emails to both the workspace admins and this address. Available on AWS and GCP.

```json
{"email": "sample_string"}
```

### `optimize_extended`

- **Display name:** Optimize Extended
- **Phase:** BETA
- **Status:** ✅ 200

Select clustering keys and optimize a table with Automatic Liquid Clustering for a proof of concept or benchmark with OPTIMIZE table_name EXTENDED.

```json
{"boolean_val": {"value": true}}
```

### `oracle_eloqua_connector`

- **Display name:** Lakeflow Connect for Oracle Eloqua
- **Phase:** BETA
- **Status:** ✅ 200

Ingest from Oracle Eloqua with a simple and efficient connector

```json
{"boolean_val": {"value": true}}
```

### `otel_collector`

- **Display name:** OpenTelemetry on Databricks
- **Phase:** GA
- **Status:** ✅ 200

Enables ingestion of OpenTelemetry data into Unity Catalog managed Delta tables for MLflow Tracing.

```json
{"boolean_val": {"value": true}}
```

### `otel_model_serving`

- **Display name:** OpenTelemetry for Databricks Model Serving
- **Phase:** GA
- **Status:** ✅ 200

OpenTelemetry log/span/metric persistence for model serving endpoints.

```json
{"boolean_val": {"value": true}}
```

### `outlook_connector`

- **Display name:** Lakeflow Connect for Outlook
- **Phase:** BETA
- **Status:** ✅ 200

Ingest from Outlook with a simple and efficient connector.

```json
{"boolean_val": {"value": true}}
```

### `pagerduty_connector`

- **Display name:** Lakeflow Connect for PagerDuty
- **Phase:** BETA
- **Status:** ✅ 200

Ingest from PagerDuty using a simple and efficient connector

```json
{"boolean_val": {"value": true}}
```

### `palantir_connector`

- **Display name:** Palantir Federation
- **Phase:** GA
- **Status:** ✅ 200

Palantir Federation lets customers govern Palantir Iceberg tables in UC and read them using DBR

```json
{"boolean_val": {"value": true}}
```

### `pat_autoscoping`

- **Display name:** Personal access tokens auto-scoping
- **Phase:** GA
- **Status:** ✅ 200

Auto-scoping narrows token permissions to match actual API usage, which reduces the risk of over-privileged tokens. New tokens with a lifetime longer than 30 days have auto-scoping on by default. Owners can turn it off or select 'all-apis' at creation. After 30 days, enabled tokens are scoped based on observed API usage. Existing tokens with 'all-apis' scope are backfilled based on historical usage. Admins and token owners are notified and can review and modify auto-assigned scopes at any time.

```json
{"boolean_val": {"value": true}}
```

### `paypal_connector`

- **Display name:** Lakeflow Connect for PayPal
- **Phase:** BETA
- **Status:** ✅ 200

Ingest from PayPal using a simple and efficient connector.

```json
{"boolean_val": {"value": true}}
```

### `pendo_connector`

- **Display name:** Lakeflow Connect for Pendo
- **Phase:** BETA
- **Status:** ✅ 200

Ingest from Pendo using a simple and efficient connector

```json
{"boolean_val": {"value": true}}
```

### `personalized_genie_one_starter_questions`

- **Display name:** Personalized Genie One Starter Questions
- **Phase:** GA
- **Status:** ✅ 200

Show starter questions in Genie One related to popular and recently viewed assets in your workspace. 

```json
{"boolean_val": {"value": true}}
```

### `pipeline_parameters`

- **Display name:** Spark Declarative Pipeline Parameters
- **Phase:** GA
- **Status:** ✅ 200

Write extensible, maintainable pipeline code by parameterizing Spark Declarative Pipelines.

```json
{"boolean_val": {"value": true}}
```

### `pipelines_user_facing_testing`

- **Display name:** Pipelines Unit Testing
- **Phase:** BETA
- **Status:** ✅ 200

Lakeflow Spark Declarative Pipelines (SDP) now supports writing Python unit tests in the web-based Lakeflow Editor. Validate Python or SQL transformation logic using mock data with isolated test execution, flexible test scope (individual tables or full pipelines), and standard pytest assertions for result validation.

```json
{"boolean_val": {"value": true}}
```

### `pkg_repo_api_cluster`

- **Display name:** Default Python package repositories in clusters created via API
- **Phase:** GA
- **Status:** ✅ 200

Apply the default Python package repositories in clusters created via API. The changes of configurations apply to newly created clusters and existing clusters upon restart.

```json
{"boolean_val": {"value": true}}
```

### `pkg_repo_dlt`

- **Display name:** Default Python package repositories in Spark Declarative Pipelines
- **Phase:** GA
- **Status:** ✅ 200

Default Python package repositories in serverless and classic Spark Declarative Pipelines (SDP). The changes of configurations apply to new pipeline runs.

```json
{"boolean_val": {"value": true}}
```

### `pkg_repo_ui_cluster`

- **Display name:** Default Python package repositories in clusters created via UI
- **Phase:** GA
- **Status:** ✅ 200

Apply the default Python package repositories in clusters created via UI. The changes of configurations apply to newly created clusters and existing clusters upon restart.

```json
{"boolean_val": {"value": true}}
```

### `port_fwd_serverless_enabled`

- **Display name:** Port forwarding to serverless compute
- **Phase:** GA
- **Status:** ✅ 200

Enable or disable port forwarding to serverless compute. Disabling it blocks control plane connectivity to open ports on target compute, including the ports the SSH tunnel uses to connect a local IDE or terminal to remote clusters.

```json
{"boolean_val": {"value": true}}
```

### `power_bi_task`

- **Display name:** Power BI task type
- **Phase:** PUBLIC_PREVIEW
- **Status:** ✅ 200

The Power BI task type in Databricks Workflows allows users to keep Power BI semantic models up-to-date with source data in Unity Catalog. The task can sync table metadata, evolving schemas, and primary/foreign key relationships. It works for DirectQuery and Import mode at the table level, allowing you to define composite models.

```json
{"boolean_val": {"value": true}}
```

### `productboard_connector`

- **Display name:** Lakeflow Connect for Productboard
- **Phase:** BETA
- **Status:** ✅ 200

Ingest from Productboard using a simple and efficient connector

```json
{"boolean_val": {"value": true}}
```

### `project_scoped_shared_compute`

- **Display name:** Project-Scoped Shared Compute
- **Phase:** BETA
- **Status:** ✅ 200

Enables project-scoped serverless compute for Git Folders. Notebooks and files in the same Git Folder share the REPL VM, filesystem, web terminal, and Python environment while notebook execution and Spark state remain isolated. Requires serverless client version 5.11 or later.

```json
{"boolean_val": {"value": true}}
```

### `publish_metric_view_to_powerbi`

- **Display name:** Publish Metric View To Powerbi
- **Phase:** GA
- **Status:** ✅ 200

Enable connectivity between UC metric views and Power BI. Once enabled, users will be able to publish UC metric views to Power BI and Databricks will create a semantic model that references the metric view.

```json
{"boolean_val": {"value": true}}
```

### `python_operator_task`

- **Display name:** Lakeflow Integrations
- **Phase:** BETA
- **Status:** ✅ 200

Extend Lakeflow Jobs with custom integrations

```json
{"boolean_val": {"value": true}}
```

### `query_perf_insights`

- **Display name:** Query performance insights
- **Phase:** GA
- **Status:** ✅ 200

When queries run, Databricks might return insights that identify opportunities to improve performance. 

```json
{"boolean_val": {"value": true}}
```

### `quickbooks_connector`

- **Display name:** Lakeflow Connect for QuickBooks
- **Phase:** BETA
- **Status:** ✅ 200

Ingest from QuickBooks using a simple and efficient connector.

```json
{"boolean_val": {"value": true}}
```

### `rabbitmq_connector`

- **Display name:** Lakeflow Connector for RabbitMQ
- **Phase:** BETA
- **Status:** ✅ 200

Ingest from RabbitMQ with a simple and efficient streaming connector.

```json
{"boolean_val": {"value": true}}
```

### `reddit_ads_connector`

- **Display name:** Lakeflow Connect for Reddit Ads
- **Phase:** BETA
- **Status:** ✅ 200

Ingest from Reddit Ads with a simple and efficient connector

```json
{"boolean_val": {"value": true}}
```

### `register_managed_iceberg`

- **Display name:** Register Iceberg Tables as Unity Catalog Managed Iceberg Tables
- **Phase:** PRIVATE_PREVIEW
- **Status:** ✅ 200

Register Iceberg tables as Unity Catalog managed Iceberg tables using their metadata file location, without copying the underlying data. Requires Databricks Runtime 19.16 or above.

```json
{"boolean_val": {"value": true}}
```

### `remote_ds_writes`

- **Display name:** Remote data sources write support on serverless compute
- **Phase:** GA
- **Status:** ✅ 200

Enables the write support on serverless compute for the remote data sources. The feature works only for writes through the DataFrame API. This feature doesnt include Lakehouse Federation writes.

```json
{"boolean_val": {"value": true}}
```

### `remote_query_tvf`

- **Display name:** Enables remote query table-valued function (remote_query).
- **Phase:** GA
- **Status:** ✅ 200

Function allows users to execute query in remote engine syntax using credentials from a Unity Catalog connection. Function is available on Databricks Runtime 17.3 or above.

```json
{"boolean_val": {"value": true}}
```

### `repo_allowlist_permission`

- **Display name:** Git URL allowlist permission
- **Phase:** GA
- **Status:** ✅ 200

Controls which Git folder operations are restricted by the workspace Git URL allowlist.

```json
{"permission": "PERMISSION_UNSPECIFIED"}
```

### `reposIpynbResultsExportPermissions`

- **Display name:** Allow repos to export IPYNB output
- **Phase:** GA
- **Status:** ✅ 200

Controls whether users can commit .ipynb notebook outputs to remote Git repositories in the workspace. Allowed values are `ALLOW` (permit committing notebook outputs) and `DISABLE` (prevent committing notebook outputs). Values are case-sensitive.

```json
{"string_val": {"value": "string"}}
```

### `reranker_finetuning`

- **Display name:** Reranker Finetuning
- **Phase:** BETA
- **Status:** ✅ 200

Fine-tune reranker models for Vector Search to improve search relevance on your data.

```json
{"boolean_val": {"value": true}}
```

### `restrict_workspace_admins`

- **Display name:** Restrict Workspace Admins
- **Phase:** GA
- **Status:** ✅ 200

The Restrict Workspace Admins setting lets you control the capabilities of workspace admins. With the setting status set to ALLOW_ALL, workspace admins can create service principal personal access tokens on behalf of any service principal in their workspace. Workspace admins can also change a job owner to any user in their workspace. And they can change the job run_as setting to any user in their workspace or to a service principal on which they have the Service Principal User role. With the setting status set to RESTRICT_TOKENS_AND_JOB_RUN_AS, workspace admins can only create personal access tokens on behalf of service principals they have the Service Principal User role on. They can also only change a job owner to themselves. And they can change the job run_as setting to themselves or to a service principal on which they have the Service Principal User role.

```json
{"status": "STATUS_UNSPECIFIED","disable_gov_tag_creation": true,"disable_domain_creation": true}
```

### `scoped_pat`

- **Display name:** Scoped personal access tokens
- **Phase:** GA
- **Status:** ✅ 200

Scoped personal access tokens (Scoped PATs) limit which APIs each token can call through specific scopes that define its permissions. The feature helps enforce least-privilege access and reduces risk if a token is compromised. You can configure scopes individually on each token and update them at any time to match the token's intended use—such as connecting BI tools, or running automation scripts.

```json
{"boolean_val": {"value": true}}
```

### `sdp_env_version`

- **Display name:** SDP Environment Version
- **Phase:** BETA
- **Status:** ✅ 200

SDP Environment Version allows Serverless SDP pipelines to select a specific, stable Python Environment Version that is decoupled from the Python environment bundled with DBR. This provides customers with a more controlled and predictable Python runtime during DBR upgrades.

```json
{"boolean_val": {"value": true}}
```

### `sdp_target_freshness`

- **Display name:** SDP Target Freshness
- **Phase:** BETA
- **Status:** ✅ 200

Enables target freshness for Lakeflow Spark Declarative Pipelines in this workspace. In continuous serverless pipelines, you can declare how fresh each table must be, and the pipeline refreshes each table only as often as its target requires.

```json
{"boolean_val": {"value": true}}
```

### `sendgrid_connector`

- **Display name:** Lakeflow Connect for SendGrid
- **Phase:** BETA
- **Status:** ✅ 200

Ingest from SendGrid with a simple and efficient connector

```json
{"boolean_val": {"value": true}}
```

### `serverless_compute`

- **Display name:** Serverless Compute Access Control
- **Phase:** GA
- **Status:** ✅ 200

Manage access to serverless compute for Notebooks, Jobs, and Pipelines. Account admins can control which users, groups, and service principals can use serverless resources.

```json
{"boolean_val": {"value": true}}
```

### `serverless_compute_rate_limit`

- **Display name:** Serverless Compute Rate Limit
- **Phase:** BETA
- **Status:** ✅ 200

Enable size configuration for Serverless Automated Compute

```json
{"boolean_val": {"value": true}}
```

### `serverless_jar_jobs`

- **Display name:** Serverless JARs
- **Phase:** GA
- **Status:** ✅ 200

Deploy Scala and Java jobs as Jars on serverless compute with faster startup, auto-scaling, and no cluster management

```json
{"boolean_val": {"value": true}}
```

### `serverless_job_env_vars`

- **Display name:** Environment variables in Lakeflow Jobs
- **Phase:** BETA
- **Status:** ✅ 200

Allows setting environment variables to tasks with serverless compute

```json
{"boolean_val": {"value": true}}
```

### `serverless_log_delivery`

- **Display name:** Serverless log delivery to Unity Catalog volumes
- **Phase:** BETA
- **Status:** ✅ 200

Allows workspace admins to configure Serverless log delivery, delivering application logs from Serverless compute to a Unity Catalog Volume. Logs arrive within ~5 minutes of job completion. Enabling this preview makes workspace configuration available; log delivery must be configured and enabled separately under Settings > Compute > Log Delivery.

```json
{"boolean_val": {"value": true}}
```

### `serverless_workload_observability`

- **Display name:** Improved Lakeflow Performance Observability
- **Phase:** GA
- **Status:** ✅ 200

Improved Lakeflow Performance Observability includes aggregates of query metrics and insights on the workload level, support for timeline view for single task runs and other improvements.

```json
{"boolean_val": {"value": true}}
```

### `session_restore_for_serverless_jobs`

- **Display name:** Session restore for serverless jobs
- **Phase:** PUBLIC_PREVIEW
- **Status:** ✅ 200

Restore Python and Spark state from any serverless job run into a notebook. Available for runs longer than 30 minutes within the last 7 days.

```json
{"boolean_val": {"value": true}}
```

### `sf_mktg_connector`

- **Display name:** Lakeflow Connect for Salesforce Marketing Cloud
- **Phase:** BETA
- **Status:** ✅ 200

Ingest from Salesforce Marketing Cloud with a simple and efficient connector.

```json
{"boolean_val": {"value": true}}
```

### `sharepoint_list_connector`

- **Display name:** SharePoint Lists Connector
- **Phase:** BETA
- **Status:** ✅ 200

Ingest from SharePoint Lists with a simple and efficient connector

```json
{"boolean_val": {"value": true}}
```

### `shield_csp_enablement_ws_db`

- **Display name:** Compliance security profile
- **Phase:** GA
- **Status:** ✅ 200

Controls whether the compliance security profile is enabled for this workspace. The compliance security profile provides a highly secure baseline (additional monitoring, a hardened compute image, enforced instance types for inter-node encryption, and other controls) that makes it easier to meet and manage applicable compliance standards. Enabling it also permanently enables enhanced security monitoring and automatic cluster update on the workspace, and adds the Enhanced Security and Compliance add-on.

```json
{"is_enabled": true,"compliance_standards": ["COMPLIANCE_STANDARD_UNSPECIFIED"],"force": true}
```

### `shield_esm_enablement_ws_db`

- **Display name:** Enhanced security monitoring
- **Phase:** GA
- **Status:** ✅ 200

Controls whether enhanced security monitoring is enabled for this workspace. Enhanced security monitoring provides a hardened compute image and additional security monitoring agents (file integrity monitoring, antivirus, and vulnerability scanning) that generate reviewable log rows. It applies to classic compute plane resources only, not serverless. If the compliance security profile is enabled on the workspace, this setting is permanently enforced.

```json
{"is_enabled": true}
```

### `shopify_connector`

- **Display name:** Lakeflow Connect for Shopify
- **Phase:** BETA
- **Status:** ✅ 200

Ingest from Shopify with a simple and efficient connector

```json
{"boolean_val": {"value": true}}
```

### `smartsheet_connector`

- **Display name:** Lakeflow Connect for Smartsheet
- **Phase:** BETA
- **Status:** ✅ 200

Ingest from Smartsheet with a simple and efficient connector.

```json
{"boolean_val": {"value": true}}
```

### `spark_connect_query_timeout`

- **Display name:** Serverless interactive execution timeout
- **Phase:** GA
- **Status:** ✅ 200

Default timeout in seconds for interactive serverless queries.

```json
{"integer_val": {"value": 0}}
```

### `sql_cond_triggers`

- **Display name:** SQL conditions for triggers
- **Phase:** BETA
- **Status:** ✅ 200

SQL conditions for trigger allow your users to configure an additional check before a job run in triggered in Lakeflow Jobs. This improves observability and allow your users to find important job runs faster.

```json
{"boolean_val": {"value": true}}
```

### `square_connector`

- **Display name:** Lakeflow Connect for Square
- **Phase:** BETA
- **Status:** ✅ 200

Ingest from Square with a simple and efficient connector

```json
{"boolean_val": {"value": true}}
```

### `standalone_mv_st_on_serverless_gc`

- **Display name:** MV and ST in Serverless Notebooks and Jobs
- **Phase:** BETA
- **Status:** ✅ 200

Feature preview to enable creating and refreshing SDP Materialized Views and Streaming Tables in Serverless Notebooks and Jobs using Serverless Generic Compute. 

```json
{"boolean_val": {"value": true}}
```

### `storeInteractiveNotebookResultsInCustomerAccount`

- **Display name:** Store interactive notebook results in customer account
- **Phase:** GA
- **Status:** ✅ 200

Stores all interactive notebook results in your workspace's cloud storage bucket instead of the Databricks-managed control plane. By default, small results are stored in the control plane and larger results in the workspace bucket. Turning on this setting stores all results in your cloud account, regardless of result size.

```json
{"boolean_val": {"value": true}}
```

### `strac_connector`

- **Display name:** Lakeflow Connect for Strac
- **Phase:** BETA
- **Status:** ✅ 200

Ingest from Strac with a simple and efficient connector

```json
{"boolean_val": {"value": true}}
```

### `supervisor_api`

- **Display name:** Supervisor API
- **Phase:** BETA
- **Status:** ✅ 200

The Supervisor API lets you build custom agents on Databricks with a single request. You specify the model, tools, and instructions, and Databricks runs the agent loop for you by calling the model, executing tools, and producing the final response, with support for background mode for long-running tasks.

```json
{"boolean_val": {"value": true}}
```

### `surveymonkey_connector`

- **Display name:** Lakeflow Connect for SurveyMonkey
- **Phase:** BETA
- **Status:** ✅ 200

Ingest from SurveyMonkey with a simple and efficient connector

```json
{"boolean_val": {"value": true}}
```

### `system_managed_job`

- **Display name:** System-Managed Job for Materialized Views & Streaming Tables
- **Phase:** BETA
- **Status:** ✅ 200

Materialized View (MV) and Streaming Table (ST) schedules now surface as a system-managed refresh job, providing improved observability and configurability. Users can view the refresh job, configure schedules and trigger frequency, set notifications for refresh runs, and choose between standard or performance-optimized execution modes directly in the Catalog Explorer.

```json
{"boolean_val": {"value": true}}
```

### `tag_propagation_workspace`

- **Display name:** Tag Propagation
- **Phase:** BETA
- **Status:** ✅ 200

Tag propagation automatically applies governed tags (when enabled per tag) to UC tables, views, and columns during DDL and DML operations.

```json
{"boolean_val": {"value": true}}
```

### `teamdesk_connector`

- **Display name:** Lakeflow Connect for TeamDesk
- **Phase:** BETA
- **Status:** ✅ 200

Ingest from TeamDesk with a simple and efficient connector

```json
{"boolean_val": {"value": true}}
```

### `third_party_agent_connectors`

- **Display name:** Third Party Connectors for Agents
- **Phase:** GA
- **Status:** ✅ 200

Controls whether Databricks AI features can invoke Databricks-provided MCP connectors to third-party services, including Google Drive, Gmail, Google Calendar, Microsoft 365, Atlassian, GitHub, Slack, and Glean, etc.

```json
{"boolean_val": {"value": true}}
```

### `third_party_agent_connectors_glean`

- **Display name:** Third Party Agent Connectors Glean
- **Phase:** BETA
- **Status:** ✅ 200

Enables the Glean connector for Databricks AI agents. Requires 'Third Party Connectors for Agents' to be enabled.

```json
{"boolean_val": {"value": true}}
```

### `throughput_optimized_serving_backend`

- **Display name:** Throughput Optimized Serving Backend for Databricks Model Serving
- **Phase:** BETA
- **Status:** ✅ 200

Enables a new backend that increases throughput for custom model serving endpoints.

```json
{"boolean_val": {"value": true}}
```

### `tiktok_ads_connector`

- **Display name:** Lakeflow Connect for TikTok Ads
- **Phase:** BETA
- **Status:** ✅ 200

Ingest from TikTok Ads with a simple and efficient connector.

```json
{"boolean_val": {"value": true}}
```

### `time_travel_abac`

- **Display name:** Time Travel on UC Managed Delta/Iceberg Tables with Attribute Based Access Controls
- **Phase:** BETA
- **Status:** ✅ 200

Time travel for ABAC-protected tables: You can use time travel (VERSION AS OF, TIMESTAMP AS OF, and @v) on Unity Catalog managed Delta/Iceberg tables protected by ABAC row filters and column masks. Row filters and column masks are enforced using the table’s current policies when reading historical snapshots. DBR 19.3 Release.

```json
{"boolean_val": {"value": true}}
```

### `time_type`

- **Display name:** Time data type
- **Phase:** BETA
- **Status:** ✅ 200

Adds the support for TIME data type to Spark. Applies to DBR 18.2+ on all SQL Warehouses, Serverless GC and Standard compute.

```json
{"boolean_val": {"value": true}}
```

### `timestamp_nano`

- **Display name:** Timestamp Nano
- **Phase:** BETA
- **Status:** ✅ 200

Enables the use for the new timestamp(9) datatype across spark, delta and photon.

```json
{"boolean_val": {"value": true}}
```

### `uc_external_secrets`

- **Display name:** External secrets for Unity Catalog
- **Phase:** GA
- **Status:** ✅ 200

Enable Unity Catalog schemas to reference secrets stored in external secret managers.

```json
{"boolean_val": {"value": true}}
```

### `uc_scala_udfs`

- **Display name:** Scala and Java UDFs in Unity Catalog
- **Phase:** GA
- **Status:** ✅ 200

Support for Scala and Java UDFs in Unity Catalog on Serverless compute (Serverless GC and DBSQL)

```json
{"boolean_val": {"value": true}}
```

### `uc_secrets`

- **Display name:** Secrets in Unity Catalog
- **Phase:** GA
- **Status:** ✅ 200

Enables creating and managing secrets across workspaces and using Unity Catalog. When enabled, users with CREATE SECRET permissions on a schema can create secrets (e.g., to store passwords or other sensitive credentials for authentication) and grant others users READ access to those. The owner of the secret and any user with READ access can then retrieve the secret value using dbutils.secrets.get(catalog, schema, secret_name), or the REST API. Secrets are stored encrypted in Databricks, and secret redaction is applied to prevent accidental exposure of the secret value. This feature is available on Databricks Runtime 17.3 LTS and above.

```json
{"boolean_val": {"value": true}}
```

### `uc_udf_dependencies`

- **Display name:** Enhanced Python UDFs in Unity Catalog
- **Phase:** GA
- **Status:** ✅ 200

Added support for custom dependencies from PyPI in UC Python UDFs (Databricks Runtime 16.2 and above), UC service credentials and batched execution (both Databricks Runtime 16.3 and above) to Python UDFs in Unity Catalog. Available on SQL warehouses (pro and serverless), serverless jobs and notebooks and UC-enabled clusters. To leverage UC Python UDF environments on serverless SQL, "Enable networking for isolated workloads in serverless SQL warehouses" must be enabled as well. Enabling this preview on serverless warehouses, jobs, and notebooks takes up to 24 hours. This preview also enables Databricks Connect Python UDF dependencies (Databricks Runtime 16.4 and above), see the docs here: https://docs.databricks.com/aws/en/dev-tools/databricks-connect/python/udf

```json
{"boolean_val": {"value": true}}
```

### `ucmr_prompt_registry`

- **Display name:** Managed MLflow Prompt Registry
- **Phase:** BETA
- **Status:** ✅ 200

Managed MLflow Prompt Registry on Databricks is a powerful tool that streamlines prompt engineering and management in your Generative AI (GenAI) applications. It enables you to version, track, and reuse prompts across your organization, helping maintain consistency and improving collaboration in prompt development.  The Prompt Registry also enables you to optimize prompts through a native integration with DSPy, delivering higher quality while minimizing time spent on manual prompt engineering.

```json
{"boolean_val": {"value": true}}
```

### `unity_ai_gateway_service_policies`

- **Display name:** Unity Gateway Service Policies
- **Phase:** BETA
- **Status:** ✅ 200

Enables request- and response-time Service Policies for Unity Gateway model services, model-provider services, and MCP services, including built-in and custom policy types.

```json
{"boolean_val": {"value": true}}
```

### `unity_gateway_custom_python_service_policies`

- **Display name:** Unity Gateway Custom Python Service Policies
- **Phase:** BETA
- **Status:** ✅ 200

Enables custom Python service policies for Unity Gateway model services, model-provider services, and MCP services. Requires the Unity Gateway Service Policies preview.

```json
{"boolean_val": {"value": true}}
```

### `unity_gateway_managed_config`

- **Display name:** Unity Gateway Managed Configuration
- **Phase:** BETA
- **Status:** ✅ 200

Lets admins centrally manage configuration in Unity Gateway.

```json
{"boolean_val": {"value": true}}
```

### `unregister_managed_iceberg`

- **Display name:** Unregister Managed Iceberg Tables from Unity Catalog
- **Phase:** PRIVATE_PREVIEW
- **Status:** ✅ 200

Remove managed Iceberg tables from Unity Catalog without deleting their underlying data or metadata files. Requires Databricks Runtime 19.16 or above.

```json
{"boolean_val": {"value": true}}
```

### `user_isolation_ws_enable`

- **Display name:** Enforce user isolation
- **Phase:** GA
- **Status:** ✅ 200

Prevents creating or starting clusters that use the No isolation shared access mode. Changes take effect when a cluster is started or restarted. This setting cannot be disabled on workspaces subject to Unity Catalog-only enforcement.

```json
{"boolean_val": {"value": true}}
```

### `variant_shredding`

- **Display name:** Variant Shredding for Optimized Read Performance on Semi-Structured Data
- **Phase:** GA
- **Status:** ✅ 200

Variant shredding extracts commonly occurring fields in semi-structured data into separate columns during writes. This significantly improves read performance, but incurs some overhead on writes. Variant shredding is supported in DBR 17.3 and above.

```json
{"boolean_val": {"value": true}}
```

### `vector_index`

- **Display name:** SQL: Vector Index Optimization
- **Phase:** BETA
- **Status:** ✅ 200

Accelerate similarity searches done with APPROX NEAREST BY with an automatically maintained vector index that lives alongside your Delta and Iceberg tables.

```json
{"boolean_val": {"value": true}}
```

### `vector_search_rerank`

- **Display name:** Vector Search Reranker
- **Phase:** GA
- **Status:** ✅ 200

When enabled, users can improve similarity search quality from Vector Search by reranking retrieved results with a specialized model. No provisioning or endpoint management required. Use the familiar similarity search APIs, and get better quality results.

```json
{"boolean_val": {"value": true}}
```

### `vectorsearch_highqps`

- **Display name:** Vector Search High QPS
- **Phase:** GA
- **Status:** ✅ 200

Vector Search High QPS enables significantly higher real-time query throughput for Vector Search by scaling endpoint capacity via replication – so you can serve more concurrent search requests without standing up or load‑balancing across multiple endpoints. In this phase, you manually increase QPS capacity by adjusting endpoint replication and monitor performance using available metrics; support for automatic scaling is planned for later releases.

```json
{"boolean_val": {"value": true}}
```

### `veeva_connector`

- **Display name:** Lakeflow Connect for Veeva
- **Phase:** BETA
- **Status:** ✅ 200

Ingest from Veeva with a simple and efficient connector.

```json
{"boolean_val": {"value": true}}
```

### `verkada_connector`

- **Display name:** Lakeflow Connect for Verkada
- **Phase:** BETA
- **Status:** ✅ 200

Ingest from Verkada with a simple and efficient connector

```json
{"boolean_val": {"value": true}}
```

### `vimeo_connector`

- **Display name:** Lakeflow Connect for Vimeo
- **Phase:** BETA
- **Status:** ✅ 200

Ingest from Vimeo with a simple and efficient connector

```json
{"boolean_val": {"value": true}}
```

### `vs_autoeval`

- **Display name:** AI Search: Quality Evaluation
- **Phase:** BETA
- **Status:** ✅ 200

AI Search Quality Evaluation enables automatic search quality evaluation for AI Search indexes, using synthetic query generation and LLM-based relevance scoring to measure recall, precision, NDCG, and other retrieval metrics.

```json
{"boolean_val": {"value": true}}
```

### `vs_full_text`

- **Display name:** AI Search: Full-Text Search
- **Phase:** BETA
- **Status:** ✅ 200

Users can create pure full-text indexes and run full-text search queries directly through the UI, Python SDK, or REST APIs. This bypasses ANN or vector search entirely and is especially valuable for use cases that require precise keyword matching.

```json
{"boolean_val": {"value": true}}
```

### `warehouse_stmt_tmout`

- **Display name:** Warehouse Statement Timeout
- **Phase:** GA
- **Status:** ✅ 200

Warehouse Statement Timeouts allow users to set a configurable value that automatically terminates queries
   after a specified number of seconds to prevent long-running operations from consuming resources indefinitely.
   This timeout setting can be configured through the SQL Warehouse APIs to suit your performance and resource management needs.

```json
{"boolean_val": {"value": true}}
```

### `wday_act_connector`

- **Display name:** Lakeflow Connect for Workday Activity Logging
- **Phase:** BETA
- **Status:** ✅ 200

Ingest from Workday Activity Logging with a simple and efficient connector.

```json
{"boolean_val": {"value": true}}
```

### `wday_hcm_connector`

- **Display name:** Lakeflow Connect for Workday HCM
- **Phase:** BETA
- **Status:** ✅ 200

Ingest from Workday HCM with a simple and efficient connector. To ingest from Workday RaaS, use the Workday Reports connector instead.

```json
{"boolean_val": {"value": true}}
```

### `wh_activity_details`

- **Display name:** Warehouse Activity Details
- **Phase:** GA
- **Status:** ✅ 200

Provides deeper visibility into SQL Warehouse usage by showing why a warehouse is running even when no queries are visible. The SQL Warehouse monitoring UI includes an activity details view in the running clusters chart, showing query execution and client-driven activity, such as open sessions or query fetching.

```json
{"boolean_val": {"value": true}}
```

### `wiz_alogs_connector`

- **Display name:** Lakeflow Connect for Wiz Audit Logs
- **Phase:** BETA
- **Status:** ✅ 200

Ingest audit logs from Wiz using a simple and efficient connector

```json
{"boolean_val": {"value": true}}
```

### `workday_data_connect_connector`

- **Display name:** Workday Data Connect Connector
- **Phase:** BETA
- **Status:** ✅ 200

Workday Data Connect Federation lets customers govern Workday Data Connect tables in UC and read them using DBR


```json
{"boolean_val": {"value": true}}
```

### `workiva_connector`

- **Display name:** Lakeflow Connect for Workiva
- **Phase:** BETA
- **Status:** ✅ 200

Ingest from Workiva with a simple and efficient connector

```json
{"boolean_val": {"value": true}}
```

### `workspace_dashboard_theme`

- **Display name:** AI/BI dashboard workspace theme
- **Phase:** GA
- **Status:** ✅ 200

A workspace theme that standardizes colors, fonts, and alignment for AI/BI dashboards. New dashboards use it by default, and authors can apply it to existing dashboards in dashboard settings.

```json
{"canvas_background_color": {"light": "sample_string","dark": "sample_string"},"widget_background_color": {"light": "sample_string","dark": "sample_string"},"widget_border_color": {"light": "sample_string","dark": "sample_string"},"font_color": {"light": "sample_string","dark": "sample_string"},"selection_color": {"light": "sample_string","dark": "sample_string"},"visualization_color_01": "sample_string","visualization_color_02": "sample_string","visualization_color_03": "sample_string","visualization_color_04": "sample_string","visualization_color_05": "sample_string","visualization_color_06": "sample_string","visualization_color_07": "sample_string","visualization_color_08": "sample_string","visualization_color_09": "sample_string","visualization_color_10": "sample_string","visualization_color_11": "sample_string","visualization_color_12": "sample_string","visualization_color_13": "sample_string","visualization_color_14": "sample_string","visualization_color_15": "sample_string","visualization_color_16": "sample_string","visualization_color_17": "sample_string","visualization_color_18": "sample_string","visualization_color_19": "sample_string","visualization_color_20": "sample_string","widget_header_alignment": "ALIGNMENT_UNSPECIFIED","font_family": "sample_string","text_box_vertical_align": "VERTICAL_ALIGN_UNSPECIFIED","widget_padding": 0,"widget_margin": 0,"widget_corner_radius": 0,"widget_shadow": 0,"sentiment_colors": {"negative": {"light": "sample_string","dark": "sample_string"},"positive": {"light": "sample_string","dark": "sample_string"},"neutral": {"light": "sample_string","dark": "sample_string"}},"continuous_gradient": {"light_mode": {"from_categorical_index": 0,"color": "sample_string","color_scheme": "sample_string","custom_sequential": {"start": {"light": "sample_string","dark": "sample_string"},"end": {"light": "sample_string","dark": "sample_string"}},"custom_diverging": {"start": {"light": "sample_string","dark": "sample_string"},"mid": {"light": "sample_string","dark": "sample_string"},"end": {"light": "sample_string","dark": "sample_string"}}},"dark_mode": {"from_categorical_index": 0,"color": "sample_string","color_scheme": "sample_string","custom_sequential": {"start": {"light": "sample_string","dark": "sample_string"},"end": {"light": "sample_string","dark": "sample_string"}},"custom_diverging": {"start": {"light": "sample_string","dark": "sample_string"},"mid": {"light": "sample_string","dark": "sample_string"},"end": {"light": "sample_string","dark": "sample_string"}}}},"font_settings": {"base": {"font_family": "sample_string","text_case": "TEXT_CASE_UNSPECIFIED","font_color": {"light": "sample_string","dark": "sample_string"},"font_size": 0,"font_weight": 0,"font_style": "FONT_STYLE_UNSPECIFIED","text_decoration": "TEXT_DECORATION_UNSPECIFIED"},"widget_title": {"font_family": "sample_string","text_case": "TEXT_CASE_UNSPECIFIED","font_color": {"light": "sample_string","dark": "sample_string"},"font_size": 0,"font_weight": 0,"font_style": "FONT_STYLE_UNSPECIFIED","text_decoration": "TEXT_DECORATION_UNSPECIFIED"},"widget_description": {"font_family": "sample_string","text_case": "TEXT_CASE_UNSPECIFIED","font_color": {"light": "sample_string","dark": "sample_string"},"font_size": 0,"font_weight": 0,"font_style": "FONT_STYLE_UNSPECIFIED","text_decoration": "TEXT_DECORATION_UNSPECIFIED"},"field_title": {"font_family": "sample_string","text_case": "TEXT_CASE_UNSPECIFIED","font_color": {"light": "sample_string","dark": "sample_string"},"font_size": 0,"font_weight": 0,"font_style": "FONT_STYLE_UNSPECIFIED","text_decoration": "TEXT_DECORATION_UNSPECIFIED"},"field_value": {"font_family": "sample_string","text_case": "TEXT_CASE_UNSPECIFIED","font_color": {"light": "sample_string","dark": "sample_string"},"font_size": 0,"font_weight": 0,"font_style": "FONT_STYLE_UNSPECIFIED","text_decoration": "TEXT_DECORATION_UNSPECIFIED"}},"mark_corner_radius": 0,"grid_line_color": {"light": "sample_string","dark": "sample_string"},"axis_line_color": {"light": "sample_string","dark": "sample_string"}}
```

### `workspace_device_code_authorization`

- **Display name:** Workspace Device Code Authorization
- **Phase:** GA
- **Status:** ✅ 200

Enables device code authorization at the workspace level, letting users authenticate via the OAuth device code flow (e.g. CLI) scoped to a specific workspace.

```json
{"boolean_val": {"value": true}}
```

### `workspace_label`

- **Display name:** Workspace Label
- **Phase:** GA
- **Status:** ✅ 200

A custom label and color badge displayed next to the workspace name in the Databricks console top navigation. Workspace administrators can use this setting to visually distinguish workspaces across environments. The value is an object with a `label` field (text string) and a `color` field (one of: `coral`, `lemon`, `lime`, `turquoise`, `indigo`, `purple`, `pink`). Both fields are empty strings when no label is set.

```json
{"label": "sample_string","color": "sample_string"}
```

### `wsfs_git_cli`

- **Display name:** Git CLI support for Git folders
- **Phase:** PUBLIC_PREVIEW
- **Status:** ✅ 200

You can now run Git CLI commands against Git folders in the Web Terminal and from notebooks. Previously, there was only support for Git operations via the UI.

```json
{"boolean_val": {"value": true}}
```

### `wt_ws_enable`

- **Display name:** Web terminal
- **Phase:** GA
- **Status:** ✅ 200

Controls whether the web terminal is enabled for this workspace. Accepts true or false when the account delegates control to workspaces. When delegation is disabled, only the account-enforced value is accepted: true if enabled, false if disabled. A Boolean value is required. For workspaces associated with an account, updates are rejected if the account's delegation setting is undefined.

```json
{"boolean_val": {"value": true}}
```

### `xero_connector`

- **Display name:** Lakeflow Connect for Xero
- **Phase:** BETA
- **Status:** ✅ 200

Ingest from Xero with a simple and efficient connector

```json
{"boolean_val": {"value": true}}
```

### `zdesk_supt_connector`

- **Display name:** Lakeflow Connect for Zendesk Support
- **Phase:** GA
- **Status:** ✅ 200

Ingest from Zendesk Support with a simple and efficient connector.

```json
{"boolean_val": {"value": true}}
```

### `zerobus_avro_support`

- **Display name:** Zerobus Ingest Avro Support
- **Phase:** BETA
- **Status:** ✅ 200

Zerobus Ingest allows you to ingest Avro-encoded records.

```json
{"boolean_val": {"value": true}}
```

### `zerobus_default_storage_write`

- **Display name:** Zerobus Ingest Default Storage
- **Phase:** GA
- **Status:** ✅ 200

Controls whether Zerobus can write into Default Storage backed tables.

```json
{"boolean_val": {"value": true}}
```

### `zerobus_ingest_core`

- **Display name:** Lakeflow Connect Zerobus Ingest
- **Phase:** GA
- **Status:** ✅ 200

Zerobus Ingest, part of Lakeflow Connect, is a robust API that allows you to efficiently push data into tables in a streaming, record-by-record, fashion, operating in a serverless multi-tenant environment to support a high volume of clients.

```json
{"boolean_val": {"value": true}}
```

### `zerobus_kafka_endpoint`

- **Display name:** Zerobus Ingest Kafka Endpoint
- **Phase:** GA
- **Status:** ✅ 200

Zerobus Kafka ingestion endpoint.

```json
{"boolean_val": {"value": true}}
```

### `zerobus_mqtt_endpoint`

- **Display name:** Zerobus Ingest MQTT Endpoint
- **Phase:** GA
- **Status:** ✅ 200

Zerobus MQTT ingestion endpoint.

```json
{"boolean_val": {"value": true}}
```

### `zerobus_rescue_column_json`

- **Display name:** Zerobus Ingest Rescue Column JSON
- **Phase:** GA
- **Status:** ✅ 200

Zerobus "rescue column" feature support for JSON ingestion.

```json
{"boolean_val": {"value": true}}
```

### `zerobus_rescue_column_proto`

- **Display name:** Zerobus Ingest Rescue Column Proto
- **Phase:** BETA
- **Status:** ✅ 200

Zerobus "rescue column" feature support for ingestion in Protobuf format

```json
{"boolean_val": {"value": true}}
```

### `zip_connector`

- **Display name:** Lakeflow Connect for Zip
- **Phase:** BETA
- **Status:** ✅ 200

Ingest from Zip with a simple and efficient connector

```json
{"boolean_val": {"value": true}}
```

### `zoho_books_connector`

- **Display name:** Lakeflow Connect for Zoho Books
- **Phase:** BETA
- **Status:** ✅ 200

Ingest from Zoho Books with a simple and efficient connector

```json
{"boolean_val": {"value": true}}
```

### `zoho_crm_connector`

- **Display name:** Lakeflow Connect for Zoho CRM
- **Phase:** BETA
- **Status:** ✅ 200

Ingest from Zoho CRM using a simple and efficient connector.

```json
{"boolean_val": {"value": true}}
```

