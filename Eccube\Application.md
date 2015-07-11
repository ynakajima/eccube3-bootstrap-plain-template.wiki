# Eccube\Application

## callback_resolver
* type : [[Silex\CallbackResolver]]

## charset
* type : string

## code.file_link_format
* type : NULL

## config
* type : array

## controllers
* type : [[Silex\ControllerCollection]]

## controllers_factory
* type : [[Silex\ControllerCollection]]

## data_collector.templates
* type : array\<[[array]]\>

## data_collectors
* type : array\<[[Closure]]\>

## data_collectors.form.extractor
* type : [[Symfony\Component\Form\Extension\DataCollector\FormDataExtractor]]

## db
* type : [[Doctrine\DBAL\Connection]]

## db.config
* type : [[Doctrine\DBAL\Configuration]]

## db.default_options
* type : array

## db.event_manager
* type : [[Doctrine\Common\EventManager]]

## db.options
* type : array

## dbs
* type : Pimple

## dbs.config
* type : Pimple

## dbs.default
* type : string

## dbs.event_manager
* type : Pimple

## dbs.options
* type : array\<[[array]]\>

## dbs.options.initializer
* type : [[Closure]]

## debug
* type : boolean

## dispatcher
* type : [[Symfony\Component\HttpKernel\Debug\TraceableEventDispatcher]]

## dispatcher_class
* type : string

## doctrine
* type : [[Saxulum\DoctrineOrmManagerRegistry\Doctrine\ManagerRegistry]]

## doctrine.orm.validator.unique_validator
* type : [[Symfony\Bridge\Doctrine\Validator\Constraints\UniqueEntityValidator]]

## eccube.event.dispatcher
* type : [[Symfony\Component\EventDispatcher\EventDispatcher]]

## eccube.event_listner.security
* type : [[Eccube\EventListner\SecurityEventListner]]

## eccube.password_encoder
* type : [[Eccube\Security\Core\Encoder\PasswordEncoder]]

## eccube.repository.base_info
* type : [[Eccube\Repository\BaseInfoRepository]]

## eccube.repository.block
* type : [[Eccube\Repository\BlockRepository]]

## eccube.repository.category
* type : [[Eccube\Repository\CategoryRepository]]

## eccube.repository.class_category
* type : [[Eccube\Repository\ClassCategoryRepository]]

## eccube.repository.class_name
* type : [[Eccube\Repository\ClassNameRepository]]

## eccube.repository.customer
* type : [[Eccube\Repository\CustomerRepository]]

## eccube.repository.customer_address
* type : [[Eccube\Repository\CustomerAddressRepository]]

## eccube.repository.customer_favorite_product
* type : [[Eccube\Repository\CustomerFavoriteProductRepository]]

## eccube.repository.delivery
* type : [[Eccube\Repository\DeliveryRepository]]

## eccube.repository.delivery_fee
* type : [[Eccube\Repository\DeliveryFeeRepository]]

## eccube.repository.delivery_time
* type : [[Eccube\Repository\DeliveryTimeRepository]]

## eccube.repository.help
* type : [[Eccube\Repository\HelpRepository]]

## eccube.repository.mail_history
* type : [[Eccube\Repository\MailHistoryRepository]]

## eccube.repository.mail_template
* type : [[Eccube\Repository\MailTemplateRepository]]

## eccube.repository.master.device_type
* type : [[Eccube\Repository\Master\DeviceTypeRepository]]

## eccube.repository.master.disp
* type : [[Eccube\Repository\Master\DispRepository]]

## eccube.repository.master.order_status
* type : [[Eccube\Repository\Master\OrderStatusRepository]]

## eccube.repository.master.page_max
* type : [[Eccube\Repository\Master\PageMaxRepository]]

## eccube.repository.master.pref
* type : [[Eccube\Repository\Master\PrefRepository]]

## eccube.repository.master.product_type
* type : [[Eccube\Repository\Master\ProductTypeRepository]]

## eccube.repository.master.sex
* type : [[Eccube\Repository\Master\SexRepository]]

## eccube.repository.master.tag
* type : [[Eccube\Repository\Master\TagRepository]]

## eccube.repository.member
* type : [[Eccube\Repository\MemberRepository]]

## eccube.repository.news
* type : [[Eccube\Repository\NewsRepository]]

## eccube.repository.order
* type : [[Eccube\Repository\OrderRepository]]

## eccube.repository.order_status
* type : [[Eccube\Repository\Master\OrderStatusRepository]]

## eccube.repository.page_layout
* type : [[Eccube\Repository\PageLayoutRepository]]

## eccube.repository.payment
* type : [[Eccube\Repository\PaymentRepository]]

## eccube.repository.payment_option
* type : [[Eccube\Repository\PaymentOptionRepository]]

## eccube.repository.plugin
* type : [[Eccube\Repository\PluginRepository]]

## eccube.repository.plugin_event_handler
* type : [[Eccube\Repository\PluginEventHandlerRepository]]

## eccube.repository.product
* type : [[Eccube\Repository\ProductRepository]]

## eccube.repository.product_class
* type : [[Eccube\Repository\ProductClassRepository]]

## eccube.repository.product_image
* type : [[Eccube\Repository\ProductImageRepository]]

## eccube.repository.product_stock
* type : [[Eccube\Repository\ProductStockRepository]]

## eccube.repository.tax_rule
* type : [[Eccube\Repository\TaxRuleRepository]]

## eccube.service.cart
* type : [[Eccube\Service\CartService]]

## eccube.service.mail
* type : [[Eccube\Service\MailService]]

## eccube.service.order
* type : [[Eccube\Service\OrderService]]

## eccube.service.plugin
* type : [[Eccube\Service\PluginService]]

## eccube.service.system
* type : [[Eccube\Service\SystemService]]

## eccube.service.tax_rule
* type : [[Eccube\Service\TaxRuleService]]

## exception_handler
* type : [[Silex\ExceptionHandler]]

## form.csrf_provider
* type : [[Symfony\Component\Form\Extension\Csrf\CsrfProvider\SessionCsrfProvider]]

## form.extension.csrf
* type : [[Symfony\Component\Form\Extension\Csrf\CsrfExtension]]

## form.extensions
* type : array

## form.factory
* type : [[Symfony\Component\Form\FormFactory]]

## form.resolved_type_factory
* type : [[Symfony\Component\Form\Extension\DataCollector\Proxy\ResolvedTypeFactoryDataCollectorProxy]]

## form.secret
* type : string

## form.type.extensions
* type : array

## form.type.guessers
* type : array

## form.types
* type : array

## kernel
* type : [[Symfony\Component\HttpKernel\HttpKernel]]

## locale
* type : string

## locale_fallbacks
* type : array\<[[string]]\>

## logger
* type : [[Symfony\Bridge\Monolog\Logger]]

## mailer
* type : [[Swift_Mailer]]

## mailer.initialized
* type : boolean

## monolog
* type : [[Symfony\Bridge\Monolog\Logger]]

## monolog.bubble
* type : boolean

## monolog.handler
* type : [[Monolog\Handler\StreamHandler]]

## monolog.handler.debug
* type : [[Symfony\Bridge\Monolog\Handler\DebugHandler]]

## monolog.level
* type : integer

## monolog.listener
* type : [[Silex\EventListener\LogListener]]

## monolog.logfile
* type : string

## monolog.logger.class
* type : string

## monolog.name
* type : string

## monolog.permission
* type : NULL

## orm.add_mapping_driver
* type : [[Closure]]

## orm.auto_generate_proxies
* type : boolean

## orm.cache.configurer
* type : [[Closure]]

## orm.cache.factory
* type : [[Closure]]

## orm.cache.factory.apc
* type : [[Closure]]

## orm.cache.factory.array
* type : [[Closure]]

## orm.cache.factory.backing_memcache
* type : [[Closure]]

## orm.cache.factory.backing_memcached
* type : [[Closure]]

## orm.cache.factory.backing_redis
* type : [[Closure]]

## orm.cache.factory.filesystem
* type : [[Closure]]

## orm.cache.factory.memcache
* type : [[Closure]]

## orm.cache.factory.memcached
* type : [[Closure]]

## orm.cache.factory.redis
* type : [[Closure]]

## orm.cache.factory.xcache
* type : [[Closure]]

## orm.cache.instances.default.hydration
* type : [[Doctrine\Common\Cache\ArrayCache]]

## orm.cache.instances.default.metadata
* type : [[Doctrine\Common\Cache\ArrayCache]]

## orm.cache.instances.default.query
* type : [[Doctrine\Common\Cache\ArrayCache]]

## orm.cache.instances.default.result
* type : [[Doctrine\Common\Cache\ArrayCache]]

## orm.cache.locator
* type : [[Closure]]

## orm.class_metadata_factory_name
* type : string

## orm.custom.functions.datetime
* type : array

## orm.custom.functions.numeric
* type : array

## orm.custom.functions.string
* type : array

## orm.custom.hydration_modes
* type : array

## orm.default_cache
* type : string

## orm.default_repository_class
* type : string

## orm.em
* type : [[Doctrine\ORM\EntityManager]]

## orm.em.config
* type : [[Doctrine\ORM\Configuration]]

## orm.em.default_options
* type : array

## orm.em.options
* type : array\<[[array]]\>

## orm.em_name_from_param_key
* type : [[Closure]]

## orm.ems
* type : Pimple

## orm.ems.config
* type : Pimple

## orm.ems.default
* type : string

## orm.ems.options
* type : array\<[[array]]\>

## orm.ems.options.initializer
* type : [[Closure]]

## orm.entity_listener_resolver
* type : [[Doctrine\ORM\Mapping\DefaultEntityListenerResolver]]

## orm.generate_psr0_mapping
* type : [[Closure]]

## orm.mapping_driver_chain.factory
* type : [[Closure]]

## orm.mapping_driver_chain.instances.default
* type : [[Doctrine\Common\Persistence\Mapping\Driver\MappingDriverChain]]

## orm.mapping_driver_chain.locator
* type : [[Closure]]

## orm.proxies_dir
* type : string

## orm.proxies_namespace
* type : string

## orm.repository_factory
* type : [[Doctrine\ORM\Repository\DefaultRepositoryFactory]]

## orm.strategy.naming
* type : [[Doctrine\ORM\Mapping\DefaultNamingStrategy]]

## orm.strategy.quote
* type : [[Doctrine\ORM\Mapping\DefaultQuoteStrategy]]

## paginator
* type : [[Closure]]

## profiler
* type : [[Symfony\Component\HttpKernel\Profiler\Profiler]]

## profiler.cache_dir
* type : string

## profiler.listener
* type : [[Symfony\Component\HttpKernel\EventListener\ProfilerListener]]

## profiler.mount_prefix
* type : string

## profiler.only_exceptions
* type : boolean

## profiler.only_master_requests
* type : boolean

## profiler.request_matcher
* type : NULL

## profiler.storage
* type : [[Symfony\Component\HttpKernel\Profiler\FileProfilerStorage]]

## profiler.templates_path
* type : string

## request
* type : [[Symfony\Component\HttpFoundation\Request]]

## request.http_port
* type : integer

## request.https_port
* type : integer

## request_context
* type : [[Symfony\Component\Routing\RequestContext]]

## request_error
* type : [[Closure]]

## request_stack
* type : [[Symfony\Component\HttpFoundation\RequestStack]]

## resolver
* type : [[Silex\ServiceControllerResolver]]

## route_class
* type : string

## route_factory
* type : [[Silex\Route]]

## routes
* type : [[Symfony\Component\Routing\RouteCollection]]

## security
* type : [[Symfony\Component\Security\Core\SecurityContext]]

## security.access_listener
* type : [[Symfony\Component\Security\Http\Firewall\AccessListener]]

## security.access_manager
* type : [[Symfony\Component\Security\Core\Authorization\AccessDecisionManager]]

## security.access_map
* type : [[Symfony\Component\Security\Http\AccessMap]]

## security.access_rules
* type : array\<[[array]]\>

## security.authentication.failure_handler._proto
* type : [[Closure]]

## security.authentication.failure_handler.admin
* type : [[Symfony\Component\Security\Http\Authentication\DefaultAuthenticationFailureHandler]]

## security.authentication.failure_handler.customer
* type : [[Symfony\Component\Security\Http\Authentication\DefaultAuthenticationFailureHandler]]

## security.authentication.logout_handler._proto
* type : [[Closure]]

## security.authentication.logout_handler.admin
* type : [[Symfony\Component\Security\Http\Logout\DefaultLogoutSuccessHandler]]

## security.authentication.logout_handler.customer
* type : [[Symfony\Component\Security\Http\Logout\DefaultLogoutSuccessHandler]]

## security.authentication.success_handler._proto
* type : [[Closure]]

## security.authentication.success_handler.admin
* type : [[Symfony\Component\Security\Http\Authentication\DefaultAuthenticationSuccessHandler]]

## security.authentication.success_handler.customer
* type : [[Symfony\Component\Security\Http\Authentication\DefaultAuthenticationSuccessHandler]]

## security.authentication_listener.admin.anonymous
* type : [[Symfony\Component\Security\Http\Firewall\AnonymousAuthenticationListener]]

## security.authentication_listener.admin.form
* type : [[Symfony\Component\Security\Http\Firewall\UsernamePasswordFormAuthenticationListener]]

## security.authentication_listener.admin.logout
* type : [[Symfony\Component\Security\Http\Firewall\LogoutListener]]

## security.authentication_listener.anonymous._proto
* type : [[Closure]]

## security.authentication_listener.customer.anonymous
* type : [[Symfony\Component\Security\Http\Firewall\AnonymousAuthenticationListener]]

## security.authentication_listener.customer.form
* type : [[Symfony\Component\Security\Http\Firewall\UsernamePasswordFormAuthenticationListener]]

## security.authentication_listener.customer.logout
* type : [[Symfony\Component\Security\Http\Firewall\LogoutListener]]

## security.authentication_listener.factory.anonymous
* type : [[Closure]]

## security.authentication_listener.factory.form
* type : [[Closure]]

## security.authentication_listener.factory.http
* type : [[Closure]]

## security.authentication_listener.factory.logout
* type : [[Closure]]

## security.authentication_listener.factory.pre_auth
* type : [[Closure]]

## security.authentication_listener.factory.remember_me
* type : [[Closure]]

## security.authentication_listener.form._proto
* type : [[Closure]]

## security.authentication_listener.http._proto
* type : [[Closure]]

## security.authentication_listener.logout._proto
* type : [[Closure]]

## security.authentication_listener.switch_user._proto
* type : [[Closure]]

## security.authentication_manager
* type : [[Symfony\Component\Security\Core\Authentication\AuthenticationProviderManager]]

## security.authentication_provider.admin.anonymous
* type : [[Symfony\Component\Security\Core\Authentication\Provider\AnonymousAuthenticationProvider]]

## security.authentication_provider.admin.dao
* type : [[Symfony\Component\Security\Core\Authentication\Provider\DaoAuthenticationProvider]]

## security.authentication_provider.anonymous._proto
* type : [[Closure]]

## security.authentication_provider.customer.anonymous
* type : [[Symfony\Component\Security\Core\Authentication\Provider\AnonymousAuthenticationProvider]]

## security.authentication_provider.customer.dao
* type : [[Symfony\Component\Security\Core\Authentication\Provider\DaoAuthenticationProvider]]

## security.authentication_provider.dao._proto
* type : [[Closure]]

## security.authentication_providers
* type : array

## security.channel_listener
* type : [[Symfony\Component\Security\Http\Firewall\ChannelListener]]

## security.context_listener._proto
* type : [[Closure]]

## security.context_listener.admin
* type : [[Symfony\Component\Security\Http\Firewall\ContextListener]]

## security.context_listener.customer
* type : [[Symfony\Component\Security\Http\Firewall\ContextListener]]

## security.encoder.digest
* type : [[Symfony\Component\Security\Core\Encoder\MessageDigestPasswordEncoder]]

## security.encoder_factory
* type : [[Symfony\Component\Security\Core\Encoder\EncoderFactory]]

## security.entry_point.admin.form
* type : [[Symfony\Component\Security\Http\EntryPoint\FormAuthenticationEntryPoint]]

## security.entry_point.customer.form
* type : [[Symfony\Component\Security\Http\EntryPoint\FormAuthenticationEntryPoint]]

## security.entry_point.form._proto
* type : [[Closure]]

## security.entry_point.http._proto
* type : [[Closure]]

## security.exception_listener._proto
* type : [[Closure]]

## security.exception_listener.admin
* type : [[Symfony\Component\Security\Http\Firewall\ExceptionListener]]

## security.exception_listener.customer
* type : [[Symfony\Component\Security\Http\Firewall\ExceptionListener]]

## security.firewall
* type : [[Symfony\Component\Security\Http\Firewall]]

## security.firewall_map
* type : [[Symfony\Component\Security\Http\FirewallMap]]

## security.firewalls
* type : array\<[[array]]\>

## security.hide_user_not_found
* type : boolean

## security.http_utils
* type : [[Symfony\Component\Security\Http\HttpUtils]]

## security.last_error
* type : [[Closure]]

## security.role_hierarchy
* type : array

## security.session_strategy
* type : [[Symfony\Component\Security\Http\Session\SessionAuthenticationStrategy]]

## security.trust_resolver
* type : [[Symfony\Component\Security\Core\Authentication\AuthenticationTrustResolver]]

## security.user_checker
* type : [[Symfony\Component\Security\Core\User\UserChecker]]

## security.user_provider.admin
* type : [[Eccube\Repository\MemberRepository]]

## security.user_provider.customer
* type : [[Eccube\Repository\CustomerRepository]]

## security.user_provider.inmemory._proto
* type : [[Closure]]

## security.validator.user_password_validator
* type : [[Symfony\Component\Security\Core\Validator\Constraints\UserPasswordValidator]]

## security.voters
* type : array

## session
* type : [[Symfony\Component\HttpFoundation\Session\Session]]

## session.default_locale
* type : string

## session.storage
* type : [[Symfony\Component\HttpFoundation\Session\Storage\NativeSessionStorage]]

## session.storage.handler
* type : [[Symfony\Component\HttpFoundation\Session\Storage\Handler\NativeFileSessionHandler]]

## session.storage.native
* type : [[Symfony\Component\HttpFoundation\Session\Storage\NativeSessionStorage]]

## session.storage.options
* type : array

## session.storage.save_path
* type : string

## session.storage.test
* type : [[Symfony\Component\HttpFoundation\Session\Storage\MockFileSessionStorage]]

## session.test
* type : boolean

## stopwatch
* type : [[Symfony\Component\Stopwatch\Stopwatch]]

## swiftmailer.options
* type : array

## swiftmailer.spool
* type : [[Swift_MemorySpool]]

## swiftmailer.spooltransport
* type : [[Swift_Transport_SpoolTransport]]

## swiftmailer.transport
* type : [[Swift_MailTransport]]

## swiftmailer.transport.authhandler
* type : [[Swift_Transport_Esmtp_AuthHandler]]

## swiftmailer.transport.buffer
* type : [[Swift_Transport_StreamBuffer]]

## swiftmailer.transport.eventdispatcher
* type : [[Swift_Events_SimpleEventDispatcher]]

## swiftmailer.use_spool
* type : boolean

## translator
* type : [[Silex\Translator]]

## translator.domains
* type : array

## translator.message_selector
* type : [[Symfony\Component\Translation\MessageSelector]]

## twig
* type : [[Twig_Environment]]

## twig.form.engine
* type : [[Symfony\Bridge\Twig\Form\TwigRendererEngine]]

## twig.form.renderer
* type : [[Symfony\Bridge\Twig\Form\TwigRenderer]]

## twig.form.templates
* type : array\<[[string]]\>

## twig.loader
* type : [[Twig_Loader_Chain]]

## twig.loader.array
* type : [[Twig_Loader_Array]]

## twig.loader.filesystem
* type : [[Twig_Loader_Filesystem]]

## twig.options
* type : array

## twig.path
* type : array

## twig.templates
* type : array

## url_generator
* type : [[Symfony\Component\Routing\Generator\UrlGenerator]]

## url_matcher
* type : [[Silex\RedirectableUrlMatcher]]

## user
* type : string

## validator
* type : [[Symfony\Component\Validator\Validator]]

## validator.mapping.class_metadata_factory
* type : [[Symfony\Component\Validator\Mapping\ClassMetadataFactory]]

## validator.object_initializers
* type : array\<[[Symfony\Bridge\Doctrine\Validator\DoctrineInitializer]]\>

## validator.validator_factory
* type : [[Silex\ConstraintValidatorFactory]]

## validator.validator_service_ids
* type : array\<[[string]]\>

## view
* type : [[Eccube\Service\ViewService]]

## web_profiler.controller.exception
* type : [[Symfony\Bundle\WebProfilerBundle\Controller\ExceptionController]]

## web_profiler.controller.profiler
* type : [[Symfony\Bundle\WebProfilerBundle\Controller\ProfilerController]]

## web_profiler.controller.router
* type : [[Symfony\Bundle\WebProfilerBundle\Controller\RouterController]]

## web_profiler.debug_toolbar.enable
* type : boolean

## web_profiler.debug_toolbar.intercept_redirects
* type : boolean

## web_profiler.debug_toolbar.position
* type : string

## web_profiler.toolbar.listener
* type : [[Symfony\Bundle\WebProfilerBundle\EventListener\WebDebugToolbarListener]]