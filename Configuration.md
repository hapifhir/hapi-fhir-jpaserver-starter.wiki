Custom configurations during deployment can be setup by specifying environment variables, such as:

`hapi.fhir.fhir_version=DSTU3`

`hapi.fhir.subscription.email.from=some@email.com`

`hapi.fhir.allowed_bundle_types=searchset,collection,message`

Alternatively, customizations can be put in their own `application.yml` file, and you can tell HAPI (Spring Boot) to look for the customizations by specifying an environment variable:

`SPRING_CONFIG_LOCATION=file:/some/directory/for/the/application.yml`

| Property | Default | Description |
| -------- | ------------- | ----------- |
| spring | | |
| &nbsp; datasource | | |
| &nbsp;&nbsp; url | | ex: `jdbc:h2:file:./target/database/h2` |
| &nbsp;&nbsp; username | sa | |
| &nbsp;&nbsp; password | null | |
| &nbsp;&nbsp; driverClassName | | ex: `org.h2.Driver` |
| &nbsp;&nbsp; max-active | 15 | |
| &nbsp; jpa | | |
| &nbsp;&nbsp; properties | | |
| &nbsp;&nbsp;&nbsp;&nbsp; hibernate.format_sql | false | |
| &nbsp;&nbsp;&nbsp;&nbsp; hibernate.show_sql | false | |
| &nbsp;&nbsp;&nbsp;&nbsp; hibernate.dialect | | ex: `org.hibernate.dialect.h2dialect` |
| &nbsp;&nbsp;&nbsp;&nbsp; hibernate.hbm2ddl.auto | update | |
| &nbsp;&nbsp;&nbsp;&nbsp; hibernate.jdbc.batch_size | 20 | |
| &nbsp;&nbsp;&nbsp;&nbsp; hibernate.cache.use_query_cache | false | |
| &nbsp;&nbsp;&nbsp;&nbsp; hibernate.cache.use_second_level_cache | false | |
| &nbsp;&nbsp;&nbsp;&nbsp; hibernate.cache.use_structured_entries | false | |
| &nbsp;&nbsp;&nbsp;&nbsp; hibernate.cache.use_minimal_puts | false | |
| &nbsp;&nbsp;&nbsp;&nbsp; hibernate.search.enabled | true | |
| &nbsp;&nbsp;&nbsp;&nbsp; hibernate.search.backend.type | lucene | |
| &nbsp;&nbsp;&nbsp;&nbsp; hibernate.search.backend.analysis.configurer | | ex: `ca.uhn.fhir.jpa.search.HapiLuceneAnalysisConfigurer` |
| &nbsp;&nbsp;&nbsp;&nbsp; hibernate.search.backend.directory.type |  | ex: local-filesystem |
| &nbsp;&nbsp;&nbsp;&nbsp; hibernate.search.backend.directory.root | | ex: target/lucenefiles |
| &nbsp;&nbsp;&nbsp;&nbsp; hibernate.search.backend.lucene_version | | ex: lucene_current |
| &nbsp; batch | | |
| &nbsp;&nbsp; job | | |
| &nbsp;&nbsp;&nbsp; enabled | false | |
| hapi | | |
| &nbsp; fhir | | |
| &nbsp;&nbsp; fhir_version | R4 | |
| &nbsp;&nbsp; use_apache_address_strategy | false | |
| &nbsp;&nbsp; use_apache_address_strategy_https | false | |
| &nbsp;&nbsp; server_address | | This is the address of the REST FHIR API hosted by the server (typically at `/fhir`). When you make a request to `/fhir/Patient` (for example) HAPI will respond with urls that are based on this configuration property, i.e. `<hapi.fhir.server_address>/Patient/Patient1`. |
| &nbsp;&nbsp; defer_indexing_for_codesystems_of_size | 101 | |
| &nbsp;&nbsp; implementationguides | | One or more implementation guides that should be loaded onto the FHIR server upon launching |
| &nbsp;&nbsp;&nbsp;&nbsp; \<ig-id> | | A unique ID for the implementation guide within the context of this config (can be anything). |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; name | | |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; version | | |
| &nbsp;&nbsp; supported_resource_types | | Array of strings that represents a list of resource types supported by the HAPI installation |
| &nbsp;&nbsp; allowed_bundle_types | | Array of strings that represent each bundle type that can be stored on the FHIR server. By default, POST /fhir/Bundle is not allowed. Add each `Bundle.type` to this configurable list to allow POST/PUT'ing Bundles on the FHIR REST API.<br />[DaoConfig.setBundleTypesAllowedForStroage](https://hapifhir.io/hapi-fhir/apidocs/hapi-fhir-jpaserver-api/ca/uhn/fhir/jpa/api/config/DaoConfig.html#setBundleTypesAllowedForStorage(java.util.Set)) |
| &nbsp;&nbsp; allow_cascading_deletes | true | |
| &nbsp;&nbsp; allow_contains_searches | true | |
| &nbsp;&nbsp; allow_external_references | true | |
| &nbsp;&nbsp; allow_multiple_delete | true | |
| &nbsp;&nbsp; allow_override_default_search_params | true | |
| &nbsp;&nbsp; allow_placeholder_references | true | |
| &nbsp;&nbsp; auto_create_placeholder_reference_targets | false | |
| &nbsp;&nbsp; cql_enabled | true | |
| &nbsp;&nbsp; default_encoding | JSON | |
| &nbsp;&nbsp; default_pretty_print | true | |
| &nbsp;&nbsp; default_page_size | 20 | |
| &nbsp;&nbsp; enable_repository_validating_interceptor | false | |
| &nbsp;&nbsp; enable_index_missing_fields | false | |
| &nbsp;&nbsp; enforce_referential_integrity_on_delete | false | |
| &nbsp;&nbsp; enforce_referential_integrity_on_write | false | |
| &nbsp;&nbsp; etag_support_enabled | true | |
| &nbsp;&nbsp; expunge_enabled | true | |
| &nbsp;&nbsp; daoconfig_client_id_strategy | null | |
| &nbsp;&nbsp; client_id_strategy | ALPHANUMERIC | This influences what IDs are accepted by Create-as-Update requests. By default, only IDs that start with letters are allowed when calling a PUT that represents creating a new resource. This can be overridden with _ANY_ and it will allow any format of resource IDs. |
| &nbsp;&nbsp; fhirpath_interceptor_enabled | false | |
| &nbsp;&nbsp; filter_search_enabled | true | |
| &nbsp;&nbsp; graphql_enabled | true | |
| &nbsp;&nbsp; narrative_enabled | true | |
| &nbsp;&nbsp; partitioning | | The presence of this property object in the config enabled partitioning/multi-tenancy. |
| &nbsp;&nbsp;&nbsp; allow_references_across_partitions | false | [PartitionSettings.setAllowReferencesAcrossPartitions](https://hapifhir.io/hapi-fhir/apidocs/hapi-fhir-jpaserver-model/ca/uhn/fhir/jpa/model/config/PartitionSettings.html#setAllowReferencesAcrossPartitions(ca.uhn.fhir.jpa.model.config.PartitionSettings.CrossPartitionReferenceMode)) |
| &nbsp;&nbsp;&nbsp; partitioning_include_in_search_hashes | false | [PartitionSettings.setIncludePartitionInSearchHashes](https://hapifhir.io/hapi-fhir/apidocs/hapi-fhir-jpaserver-model/ca/uhn/fhir/jpa/model/config/PartitionSettings.html#setIncludePartitionInSearchHashes(boolean)) |
| &nbsp;&nbsp; cors | | |
| &nbsp;&nbsp;&nbsp; allow_Credentials | true | |
| &nbsp;&nbsp;&nbsp; allowed_origin | * | Array of strings that can represent multiple origins allowed by CORS. This affects how the FHIR REST API responds with the `Allowed-Origin` header. |
| &nbsp;&nbsp; logger | | |
| &nbsp;&nbsp;&nbsp;&nbsp; error_format | 'ERROR - ${requestVerb} ${requestUrl}' | |
| &nbsp;&nbsp;&nbsp;&nbsp; format | | The format of the log messages |
| &nbsp;&nbsp;&nbsp;&nbsp; log_exceptions | true | |
| &nbsp;&nbsp;&nbsp;&nbsp; name | fhirtest.access | |
| &nbsp;&nbsp; max_binary_size | 104857600 | |
| &nbsp;&nbsp; max_page_size | 200 | |
| &nbsp;&nbsp; retain_cached_searches_mins | 60 | |
| &nbsp;&nbsp; reuse_cached_search_results_millis | 60000 | |
| &nbsp;&nbsp; tester | | One or more objects representing a tester configuration. This influences what FHIR servers are available in the UI for the user to test against _using_ the UI. |
| &nbsp;&nbsp;&nbsp;&nbsp; \<tester-id> | | The ID of the FHIR server. This can be any unique id within this config. |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; name | | The name of the FHIR Server to display in the UI in the drop-down. |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; server_address | | The address of the FHIR server that should be used for testing when this FHIR server is selected in the UI. |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; refuse_to_fetch_third_party_urls | | |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; fhir_version | | The version that the FHIR server represents (i.e. r4) |
| &nbsp;&nbsp; validation | | |
| &nbsp;&nbsp;&nbsp; requests_enabled | true | |
| &nbsp;&nbsp;&nbsp; responses_enabled | true | |
| &nbsp;&nbsp; binary_storage_enabled | true | |
| &nbsp;&nbsp; bulk_export_enabled | true | |
| &nbsp;&nbsp; subscription | | |
| &nbsp;&nbsp;&nbsp;&nbsp; resthook_enabled | false | |
| &nbsp;&nbsp;&nbsp;&nbsp; websocket_enabled | false | |
| &nbsp;&nbsp;&nbsp;&nbsp; email | | |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; from | | The from address to use when sending subscription emails |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; host | | The host name or IP of the email server to send the email with |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; port | | The port of the email server (i.e. 25) |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; username | | The username to authenticate with on the email server |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; password | | The password to authenticate with on the email server |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; auth | | Boolean (true or false). Indicates if authenticate is required by the email server. |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; startTlsEnable | | Boolean (true or false). Indicates if connections to the email server initialize with `STARTTLS` |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; startTlsRequired | | Boolean (true or false). Indicates that the email server requires `STARTTLS`. |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; quitWait | | |
| &nbsp;&nbsp; lastn_enabled | true | |
| &nbsp;&nbsp; normalized_quantity_search_level | 2 | |
| elasticsearch | | |
| &nbsp;&nbsp; debug | | |
| &nbsp;&nbsp;&nbsp;&nbsp; pretty_print_json_log | false | |
| &nbsp;&nbsp;&nbsp;&nbsp; refresh_after_write | false | |
| &nbsp;&nbsp; enabled | false | |
| &nbsp;&nbsp; password | SomePassword | |
| &nbsp;&nbsp; required_index_status | | |
| &nbsp;&nbsp; rest_url | | |
| &nbsp;&nbsp; protocol | | |
| &nbsp;&nbsp; schema_management_strategy | | |
| &nbsp;&nbsp; username | | |