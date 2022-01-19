Some of the following content is now obsolete. Merchant registration process has been updated.

Terminology
* User : all of the customers and merchants.
* Customer : normally a customer already has corresponding account in merchant side. Or they can transfer the funds from/to another individual customer as well.
* Merchant : a merchant accepts funds from a customer or sends funds to a customer. Some of the merchants integrate their system with sticpay pay API or withdrawal API.

![new_log_system_1](/Users/kimjungho/Desktop/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA%202022-01-19%20%E1%84%8B%E1%85%A9%E1%84%8C%E1%85%A5%E1%86%AB%209.44.04.png)
"ㅇ log file name :   opensearch_{index_pattern}_{YYYYMMDD}.log ㅇ parameters  :   get_logger({index_pattern}, {controller}, {service})->debug($message, $context)"					
index_pattern	log_file_name	etc	index_pattern / controller / service		
			index_pattern	controller	service
batch	bitgo		batch	bitgo	-
	bhex_deposit			bhex_deposit	-
	callback_daemon			callback_daemon	-
	callback_monitoring			callback_monitoring	-
	prices			prices	-
	reports_log_file			reports_log_file	-
	transaction_history			transaction_history	-
admin	CI_system		admin	CI_system	-
	id_scan			id_scan	-
	phone_verification			phone_verification	-
	success_instant	email		success_instant	-
	subscription	email		subscription	-
core	adena_api		core	adena_api	-
	adena_captcha			adena_captcha	-
	balance_tracking			balance_tracking	-
	bet			bet	-
	bpay			bpay	-
	cashback			cashback	-
	core			core	-
	curfex			curfex	-
	currency_layer			currency_layer	-
	crypto_index			crypto_index	-
	email_verification			email_verification	-
	fx			fx	-
	kms			kms	-
	landfx			landfx	-
	login_attempts			login_attempts	-
	oauth			oauth	-
	recaptcha			recaptcha	-
	secure_form_verification			secure_form_verification	-
	sms_verification			sms_verification	-
	translate			translate	-
	upop			upop	-
	user_cooldown			user_cooldown	-
	utransfer			utransfer	-
	wafv2			wafv2	-
pay	api_pay		pay	api_pay	v1
	curl_error			curl_error	-
	pay			pay	1.1
	pays			pays	v2
api	accounts		api	accounts	v1  ||  v2
	ads			ads	v1
	api_query			api_query	v1
	api_transaction			api_transaction	v1
	api_wallets			api_wallets	v1
	api_withdraw			api_withdraw	v1
	bank_accounts			bank_accounts	v1
	bhex			bhex	v1
	bhex_withdraw			bhex_withdraw	v1
	clients			clients	v1
	client_header			client_header	-
	client_validation			client_validation	-
	countries			countries	v1
	currencies			currencies	v1
	deposits			deposits	v1  ||  v2
	documents			documents	v1  ||  v2
	exchanges			exchanges	v1
	histories			histories	v1  ||  v2
	honeygram			honeygram	-
	localization			localization	v1
	menus			menus	v1
	notice			notice	v1
	promotions			promotions	v1
	rest_api_errors			rest_api_errors	-
	settings			settings	v2
	stic_cards	v2 sticcards와 통합		stic_cards	v1  ||  v2
	support			support	v1  ||  v2
	transfers			transfers	v1  ||  v2
	two_factor_authentication			two_factor_authentication	v1
	utilities			utilities	v2
	version			version	v1
	wallets			wallets	v1  ||  v2
	withdrawals			withdrawals	v1  ||  v2