New Log System

* log file name : opensearch_{index_pattern}_{YYYYMMDD}.log
* parameters : get_logger({index_pattern}, {controller}, {service})->debug($message, $context)

|index_pattern|controller|service||index_pattern|controller|service|
|---|---|---|-----|---|---|---|
|batch|bitgo|-||api|accounts|v1 / v2|
||bhex_deposit|-|||ads|v1|
||callback_daemon|-|||api_query|v1|
||callback_monitoring|-|||api_transaction|v1|
||prices|-|||api_wallets|v1|
||reports_log_file|-|||api_withdraw|v1|
||transaction_history|-|||bank_accounts|v1|
|admin|CI_system|-|||bhex|v1|
||id_scan|-|||bhex_withdraw|v1|
||phone_verification|-|||clients|v1|
||success_instant|-|||client_header|-|
||subscription|-|||client_validation|-|
|core|adena_api|-|||countries|v1|
||adena_captcha|-|||currencies|v1|
||balance_tracking|-|||deposits|v1 / v2|
||bet|-|||documents|v1 / v2|
||bpay|-|||exchanges|v1|
||cashback|-|||histories|v1 / v2|
||core|-|||honeygram|-|
||curfex|-|||localization|v1|
||currency_layer|-|||menus|v1|
||crypto_index|-|||notice|v1|
||email_verification|-|||promotions|v1|
||fx|-|||rest_api_errors|-|
||kms|-|||settings|v2|
||landfx|-|||stic_cards|v1 / v2|
||login_attempts|-|||support|v1 / v2|
||oauth|-|||transfers|v1 / v2|
||recaptcha|-|||two_factor_authentication|v1|
||secure_form_verification|-|||utilities|v2|
||sms_verification|-|||version|v1|
||translate|-|||wallets|v1 / v2|
||upop|-|||withdrawals|v1 / v2|
||user_cooldown|-|||||
||utransfer|-|||||
||wafv2|-|||||
|pay|api_pay|v1|||||
||curl_error|-|||||
||pay|1.1|||||
||pays|v2|||||