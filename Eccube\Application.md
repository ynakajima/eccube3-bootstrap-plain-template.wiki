# app : Eccube\Application

> [Pimple](http://pimple.sensiolabs.org/) のコンテナオブジェクト

* `callback_resolver` : Silex\CallbackResolver
* `charset` : string
* `code.file_link_format` : NULL
* `config` : array
* `controllers` : Silex\ControllerCollection
* `controllers_factory` : Silex\ControllerCollection
* `data_collector.templates` : array
* `data_collectors` : array
* `data_collectors.form.extractor` : Symfony\Component\Form\Extension\DataCollector\FormDataExtractor
* `db` : Doctrine\DBAL\Connection
 * `configuration` : object `getConfiguration()`
 * `database` : string `getDatabase()`
 * `databasePlatform` : object `getDatabasePlatform()`
 * `driver` : object `getDriver()`
 * `eventManager` : object `getEventManager()`
 * `expressionBuilder` : object `getExpressionBuilder()`
 * `host` : string `getHost()`
 * `nestTransactionsWithSavepoints` : boolean `getNestTransactionsWithSavepoints()`
 * `params` : array `getParams()`
 * `password` : string `getPassword()`
 * `port` : NULL `getPort()`
 * `schemaManager` : object `getSchemaManager()`
 * `transactionIsolation` : integer `getTransactionIsolation()`
 * `transactionNestingLevel` : integer `getTransactionNestingLevel()`
 * `username` : string `getUsername()`
 * `wrappedConnection` : object `getWrappedConnection()`
 * `autoCommit` : boolean `isAutoCommit()`
 * `connected` : boolean `isConnected()`
 * `transactionActive` : boolean `isTransactionActive()`
* `db.config` : Doctrine\DBAL\Configuration
 * `autoCommit` : boolean `getAutoCommit()`
 * `filterSchemaAssetsExpression` : NULL `getFilterSchemaAssetsExpression()`
 * `resultCacheImpl` : NULL `getResultCacheImpl()`
 * `sQLLogger` : object `getSQLLogger()`
* `db.default_options` : array
* `db.event_manager` : Doctrine\Common\EventManager
* `db.options` : array
* `dbs` : Pimple
 * `default` : Doctrine\DBAL\Connection
  * `configuration` : object `getConfiguration()`
  * `database` : string `getDatabase()`
  * `databasePlatform` : object `getDatabasePlatform()`
  * `driver` : object `getDriver()`
  * `eventManager` : object `getEventManager()`
  * `expressionBuilder` : object `getExpressionBuilder()`
  * `host` : string `getHost()`
  * `nestTransactionsWithSavepoints` : boolean `getNestTransactionsWithSavepoints()`
  * `params` : array `getParams()`
  * `password` : string `getPassword()`
  * `port` : NULL `getPort()`
  * `schemaManager` : object `getSchemaManager()`
  * `transactionIsolation` : integer `getTransactionIsolation()`
  * `transactionNestingLevel` : integer `getTransactionNestingLevel()`
  * `username` : string `getUsername()`
  * `wrappedConnection` : object `getWrappedConnection()`
  * `autoCommit` : boolean `isAutoCommit()`
  * `connected` : boolean `isConnected()`
  * `transactionActive` : boolean `isTransactionActive()`
* `dbs.config` : Pimple
 * `default` : Doctrine\DBAL\Configuration
  * `autoCommit` : boolean `getAutoCommit()`
  * `filterSchemaAssetsExpression` : NULL `getFilterSchemaAssetsExpression()`
  * `resultCacheImpl` : NULL `getResultCacheImpl()`
  * `sQLLogger` : object `getSQLLogger()`
* `dbs.default` : string
* `dbs.event_manager` : Pimple
 * `default` : Doctrine\Common\EventManager
* `dbs.options` : array
* `dbs.options.initializer` : Closure
* `debug` : boolean
* `dispatcher` : Symfony\Component\HttpKernel\Debug\TraceableEventDispatcher
 * `calledListeners` : array `getCalledListeners()`
 * `notCalledListeners` : array `getNotCalledListeners()`
* `dispatcher_class` : string
* `doctrine` : Saxulum\DoctrineOrmManagerRegistry\Doctrine\ManagerRegistry
 * `connectionNames` : array `getConnectionNames()`
 * `connections` : array `getConnections()`
 * `defaultConnectionName` : string `getDefaultConnectionName()`
 * `defaultManagerName` : string `getDefaultManagerName()`
 * `managerNames` : array `getManagerNames()`
 * `managers` : array `getManagers()`
* `doctrine.orm.validator.unique_validator` : Symfony\Bridge\Doctrine\Validator\Constraints\UniqueEntityValidator
* `eccube.event.dispatcher` : Symfony\Component\EventDispatcher\EventDispatcher
* `eccube.event_listner.security` : Eccube\EventListner\SecurityEventListner
* `eccube.password_encoder` : Eccube\Security\Core\Encoder\PasswordEncoder
* `eccube.repository.base_info` : Eccube\Repository\BaseInfoRepository
 * `className` : string `getClassName()`
* `eccube.repository.block` : Eccube\Repository\BlockRepository
 * `className` : string `getClassName()`
* `eccube.repository.category` : Eccube\Repository\CategoryRepository
 * `className` : string `getClassName()`
 * `totalCount` : string `getTotalCount()`
* `eccube.repository.class_category` : Eccube\Repository\ClassCategoryRepository
 * `className` : string `getClassName()`
* `eccube.repository.class_name` : Eccube\Repository\ClassNameRepository
 * `className` : string `getClassName()`
 * `list` : array `getList()`
* `eccube.repository.customer` : Eccube\Repository\CustomerRepository
 * `className` : string `getClassName()`
 * `resetPassword` : string `getResetPassword()`
* `eccube.repository.customer_address` : Eccube\Repository\CustomerAddressRepository
 * `className` : string `getClassName()`
* `eccube.repository.customer_favorite_product` : Eccube\Repository\CustomerFavoriteProductRepository
 * `className` : string `getClassName()`
* `eccube.repository.delivery` : Eccube\Repository\DeliveryRepository
 * `className` : string `getClassName()`
* `eccube.repository.delivery_fee` : Eccube\Repository\DeliveryFeeRepository
 * `className` : string `getClassName()`
* `eccube.repository.delivery_time` : Eccube\Repository\DeliveryTimeRepository
 * `className` : string `getClassName()`
* `eccube.repository.help` : Eccube\Repository\HelpRepository
 * `className` : string `getClassName()`
* `eccube.repository.mail_history` : Eccube\Repository\MailHistoryRepository
 * `className` : string `getClassName()`
* `eccube.repository.mail_template` : Eccube\Repository\MailTemplateRepository
 * `className` : string `getClassName()`
* `eccube.repository.master.device_type` : Eccube\Repository\Master\DeviceTypeRepository
 * `className` : string `getClassName()`
* `eccube.repository.master.disp` : Eccube\Repository\Master\DispRepository
 * `className` : string `getClassName()`
* `eccube.repository.master.order_status` : Eccube\Repository\Master\OrderStatusRepository
 * `className` : string `getClassName()`
* `eccube.repository.master.page_max` : Eccube\Repository\Master\PageMaxRepository
 * `className` : string `getClassName()`
* `eccube.repository.master.pref` : Eccube\Repository\Master\PrefRepository
 * `className` : string `getClassName()`
* `eccube.repository.master.product_type` : Eccube\Repository\Master\ProductTypeRepository
 * `className` : string `getClassName()`
* `eccube.repository.master.sex` : Eccube\Repository\Master\SexRepository
 * `className` : string `getClassName()`
* `eccube.repository.master.tag` : Eccube\Repository\Master\TagRepository
 * `className` : string `getClassName()`
* `eccube.repository.member` : Eccube\Repository\MemberRepository
 * `className` : string `getClassName()`
* `eccube.repository.news` : Eccube\Repository\NewsRepository
 * `className` : string `getClassName()`
* `eccube.repository.order` : Eccube\Repository\OrderRepository
 * `className` : string `getClassName()`
 * `new` : array `getNew()`
* `eccube.repository.order_status` : Eccube\Repository\Master\OrderStatusRepository
 * `className` : string `getClassName()`
* `eccube.repository.page_layout` : Eccube\Repository\PageLayoutRepository
 * `className` : string `getClassName()`
* `eccube.repository.payment` : Eccube\Repository\PaymentRepository
 * `className` : string `getClassName()`
* `eccube.repository.payment_option` : Eccube\Repository\PaymentOptionRepository
 * `className` : string `getClassName()`
* `eccube.repository.plugin` : Eccube\Repository\PluginRepository
 * `className` : string `getClassName()`
* `eccube.repository.plugin_event_handler` : Eccube\Repository\PluginEventHandlerRepository
 * `className` : string `getClassName()`
 * `handlers` : array `getHandlers()`
* `eccube.repository.product` : Eccube\Repository\ProductRepository
 * `className` : string `getClassName()`
* `eccube.repository.product_class` : Eccube\Repository\ProductClassRepository
 * `className` : string `getClassName()`
* `eccube.repository.product_image` : Eccube\Repository\ProductImageRepository
 * `className` : string `getClassName()`
* `eccube.repository.product_stock` : Eccube\Repository\ProductStockRepository
 * `className` : string `getClassName()`
* `eccube.repository.tax_rule` : Eccube\Repository\TaxRuleRepository
 * `className` : string `getClassName()`
 * `list` : array `getList()`
* `eccube.service.cart` : Eccube\Service\CartService
 * `canAddProductType` : NULL `getCanAddProductType()`
 * `cart` : object `getCart()`
 * `errors` : array `getErrors()`
 * `messages` : array `getMessages()`
 * `preOrderId` : NULL `getPreOrderId()`
 * `locked` : boolean `isLocked()`
* `eccube.service.mail` : Eccube\Service\MailService
* `eccube.service.order` : Eccube\Service\OrderService
* `eccube.service.plugin` : Eccube\Service\PluginService
* `eccube.service.system` : Eccube\Service\SystemService
 * `dbversion` : string `getDbversion()`
* `eccube.service.tax_rule` : Eccube\Service\TaxRuleService
* `exception_handler` : Silex\ExceptionHandler
 * `subscribedEvents` : array `getSubscribedEvents()`
* `form.csrf_provider` : Symfony\Component\Form\Extension\Csrf\CsrfProvider\SessionCsrfProvider
* `form.extension.csrf` : Symfony\Component\Form\Extension\Csrf\CsrfExtension
 * `typeGuesser` : NULL `getTypeGuesser()`
* `form.extensions` : array
* `form.factory` : Symfony\Component\Form\FormFactory
* `form.resolved_type_factory` : Symfony\Component\Form\Extension\DataCollector\Proxy\ResolvedTypeFactoryDataCollectorProxy
* `form.secret` : string
* `form.type.extensions` : array
* `form.type.guessers` : array
* `form.types` : array
* `kernel` : Symfony\Component\HttpKernel\HttpKernel
* `locale` : string
* `locale_fallbacks` : array
* `logger` : Symfony\Bridge\Monolog\Logger
 * `handlers` : array `getHandlers()`
 * `levels` : array `getLevels()`
 * `logs` : array `getLogs()`
 * `name` : string `getName()`
 * `processors` : array `getProcessors()`
* `mailer` : Swift_Mailer
 * `transport` : object `getTransport()`
* `mailer.initialized` : boolean
* `monolog` : Symfony\Bridge\Monolog\Logger
 * `handlers` : array `getHandlers()`
 * `levels` : array `getLevels()`
 * `logs` : array `getLogs()`
 * `name` : string `getName()`
 * `processors` : array `getProcessors()`
* `monolog.bubble` : boolean
* `monolog.handler` : Monolog\Handler\StreamHandler
 * `bubble` : boolean `getBubble()`
 * `formatter` : object `getFormatter()`
 * `level` : integer `getLevel()`
* `monolog.handler.debug` : Symfony\Bridge\Monolog\Handler\DebugHandler
 * `bubble` : boolean `getBubble()`
 * `formatter` : object `getFormatter()`
 * `level` : integer `getLevel()`
 * `logs` : array `getLogs()`
 * `records` : array `getRecords()`
* `monolog.level` : integer
* `monolog.listener` : Silex\EventListener\LogListener
 * `subscribedEvents` : array `getSubscribedEvents()`
* `monolog.logfile` : string
* `monolog.logger.class` : string
* `monolog.name` : string
* `monolog.permission` : NULL
* `orm.add_mapping_driver` : Closure
* `orm.auto_generate_proxies` : boolean
* `orm.cache.configurer` : Closure
* `orm.cache.factory` : Closure
* `orm.cache.factory.apc` : Closure
* `orm.cache.factory.array` : Closure
* `orm.cache.factory.backing_memcache` : Closure
* `orm.cache.factory.backing_memcached` : Closure
* `orm.cache.factory.backing_redis` : Closure
* `orm.cache.factory.filesystem` : Closure
* `orm.cache.factory.memcache` : Closure
* `orm.cache.factory.memcached` : Closure
* `orm.cache.factory.redis` : Closure
* `orm.cache.factory.xcache` : Closure
* `orm.cache.instances.default.hydration` : Doctrine\Common\Cache\ArrayCache
 * `namespace` : string `getNamespace()`
 * `stats` : NULL `getStats()`
* `orm.cache.instances.default.metadata` : Doctrine\Common\Cache\ArrayCache
 * `namespace` : string `getNamespace()`
 * `stats` : NULL `getStats()`
* `orm.cache.instances.default.query` : Doctrine\Common\Cache\ArrayCache
 * `namespace` : string `getNamespace()`
 * `stats` : NULL `getStats()`
* `orm.cache.instances.default.result` : Doctrine\Common\Cache\ArrayCache
 * `namespace` : string `getNamespace()`
 * `stats` : NULL `getStats()`
* `orm.cache.locator` : Closure
* `orm.class_metadata_factory_name` : string
* `orm.custom.functions.datetime` : array
* `orm.custom.functions.numeric` : array
* `orm.custom.functions.string` : array
* `orm.custom.hydration_modes` : array
* `orm.default_cache` : string
* `orm.default_repository_class` : string
* `orm.em` : Doctrine\ORM\EntityManager
 * `configuration` : object `getConfiguration()`
 * `connection` : object `getConnection()`
 * `eventManager` : object `getEventManager()`
 * `expressionBuilder` : object `getExpressionBuilder()`
 * `filters` : object `getFilters()`
 * `metadataFactory` : object `getMetadataFactory()`
 * `proxyFactory` : object `getProxyFactory()`
 * `unitOfWork` : object `getUnitOfWork()`
 * `filtersStateClean` : boolean `isFiltersStateClean()`
 * `open` : boolean `isOpen()`
* `orm.em.config` : Doctrine\ORM\Configuration
 * `autoCommit` : boolean `getAutoCommit()`
 * `autoGenerateProxyClasses` : boolean `getAutoGenerateProxyClasses()`
 * `classMetadataFactoryName` : string `getClassMetadataFactoryName()`
 * `defaultRepositoryClassName` : string `getDefaultRepositoryClassName()`
 * `entityListenerResolver` : object `getEntityListenerResolver()`
 * `filterSchemaAssetsExpression` : NULL `getFilterSchemaAssetsExpression()`
 * `hydrationCacheImpl` : object `getHydrationCacheImpl()`
 * `metadataCacheImpl` : object `getMetadataCacheImpl()`
 * `metadataDriverImpl` : object `getMetadataDriverImpl()`
 * `namingStrategy` : object `getNamingStrategy()`
 * `proxyDir` : string `getProxyDir()`
 * `proxyNamespace` : string `getProxyNamespace()`
 * `queryCacheImpl` : object `getQueryCacheImpl()`
 * `quoteStrategy` : object `getQuoteStrategy()`
 * `repositoryFactory` : object `getRepositoryFactory()`
 * `resultCacheImpl` : object `getResultCacheImpl()`
 * `sQLLogger` : NULL `getSQLLogger()`
* `orm.em.default_options` : array
* `orm.em.options` : array
* `orm.em_name_from_param_key` : Closure
* `orm.ems` : Pimple
 * `default` : Doctrine\ORM\EntityManager
  * `configuration` : object `getConfiguration()`
  * `connection` : object `getConnection()`
  * `eventManager` : object `getEventManager()`
  * `expressionBuilder` : object `getExpressionBuilder()`
  * `filters` : object `getFilters()`
  * `metadataFactory` : object `getMetadataFactory()`
  * `proxyFactory` : object `getProxyFactory()`
  * `unitOfWork` : object `getUnitOfWork()`
  * `filtersStateClean` : boolean `isFiltersStateClean()`
  * `open` : boolean `isOpen()`
* `orm.ems.config` : Pimple
 * `default` : Doctrine\ORM\Configuration
  * `autoCommit` : boolean `getAutoCommit()`
  * `autoGenerateProxyClasses` : boolean `getAutoGenerateProxyClasses()`
  * `classMetadataFactoryName` : string `getClassMetadataFactoryName()`
  * `defaultRepositoryClassName` : string `getDefaultRepositoryClassName()`
  * `entityListenerResolver` : object `getEntityListenerResolver()`
  * `filterSchemaAssetsExpression` : NULL `getFilterSchemaAssetsExpression()`
  * `hydrationCacheImpl` : object `getHydrationCacheImpl()`
  * `metadataCacheImpl` : object `getMetadataCacheImpl()`
  * `metadataDriverImpl` : object `getMetadataDriverImpl()`
  * `namingStrategy` : object `getNamingStrategy()`
  * `proxyDir` : string `getProxyDir()`
  * `proxyNamespace` : string `getProxyNamespace()`
  * `queryCacheImpl` : object `getQueryCacheImpl()`
  * `quoteStrategy` : object `getQuoteStrategy()`
  * `repositoryFactory` : object `getRepositoryFactory()`
  * `resultCacheImpl` : object `getResultCacheImpl()`
  * `sQLLogger` : NULL `getSQLLogger()`
* `orm.ems.default` : string
* `orm.ems.options` : array
* `orm.ems.options.initializer` : Closure
* `orm.entity_listener_resolver` : Doctrine\ORM\Mapping\DefaultEntityListenerResolver
* `orm.generate_psr0_mapping` : Closure
* `orm.mapping_driver_chain.factory` : Closure
* `orm.mapping_driver_chain.instances.default` : Doctrine\Common\Persistence\Mapping\Driver\MappingDriverChain
 * `allClassNames` : array `getAllClassNames()`
 * `defaultDriver` : NULL `getDefaultDriver()`
 * `drivers` : array `getDrivers()`
* `orm.mapping_driver_chain.locator` : Closure
* `orm.proxies_dir` : string
* `orm.proxies_namespace` : string
* `orm.repository_factory` : Doctrine\ORM\Repository\DefaultRepositoryFactory
* `orm.strategy.naming` : Doctrine\ORM\Mapping\DefaultNamingStrategy
* `orm.strategy.quote` : Doctrine\ORM\Mapping\DefaultQuoteStrategy
* `paginator` : Closure
* `profiler` : Symfony\Component\HttpKernel\Profiler\Profiler
* `profiler.cache_dir` : string
* `profiler.listener` : Symfony\Component\HttpKernel\EventListener\ProfilerListener
 * `subscribedEvents` : array `getSubscribedEvents()`
* `profiler.mount_prefix` : string
* `profiler.only_exceptions` : boolean
* `profiler.only_master_requests` : boolean
* `profiler.request_matcher` : NULL
* `profiler.storage` : Symfony\Component\HttpKernel\Profiler\FileProfilerStorage
* `profiler.templates_path` : string
* `request` : Symfony\Component\HttpFoundation\Request
 * `acceptableContentTypes` : array `getAcceptableContentTypes()`
 * `basePath` : string `getBasePath()`
 * `baseUrl` : string `getBaseUrl()`
 * `charsets` : array `getCharsets()`
 * `clientIp` : string `getClientIp()`
 * `clientIps` : array `getClientIps()`
 * `contentType` : NULL `getContentType()`
 * `defaultLocale` : string `getDefaultLocale()`
 * `eTags` : array `getETags()`
 * `encodings` : array `getEncodings()`
 * `host` : string `getHost()`
 * `httpHost` : string `getHttpHost()`
 * `httpMethodParameterOverride` : boolean `getHttpMethodParameterOverride()`
 * `languages` : array `getLanguages()`
 * `locale` : string `getLocale()`
 * `method` : string `getMethod()`
 * `password` : NULL `getPassword()`
 * `pathInfo` : string `getPathInfo()`
 * `port` : integer `getPort()`
 * `queryString` : NULL `getQueryString()`
 * `realMethod` : string `getRealMethod()`
 * `requestUri` : string `getRequestUri()`
 * `scheme` : string `getScheme()`
 * `schemeAndHttpHost` : string `getSchemeAndHttpHost()`
 * `scriptName` : string `getScriptName()`
 * `session` : object `getSession()`
 * `trustedHosts` : array `getTrustedHosts()`
 * `trustedProxies` : array `getTrustedProxies()`
 * `uri` : string `getUri()`
 * `user` : NULL `getUser()`
 * `userInfo` : NULL `getUserInfo()`
 * `methodSafe` : boolean `isMethodSafe()`
 * `noCache` : boolean `isNoCache()`
 * `secure` : boolean `isSecure()`
 * `xmlHttpRequest` : boolean `isXmlHttpRequest()`
* `request.http_port` : integer
* `request.https_port` : integer
* `request_context` : Symfony\Component\Routing\RequestContext
 * `baseUrl` : string `getBaseUrl()`
 * `host` : string `getHost()`
 * `httpPort` : integer `getHttpPort()`
 * `httpsPort` : integer `getHttpsPort()`
 * `method` : string `getMethod()`
 * `parameters` : array `getParameters()`
 * `pathInfo` : string `getPathInfo()`
 * `queryString` : string `getQueryString()`
 * `scheme` : string `getScheme()`
* `request_error` : Closure
* `request_stack` : Symfony\Component\HttpFoundation\RequestStack
 * `currentRequest` : object `getCurrentRequest()`
 * `masterRequest` : object `getMasterRequest()`
 * `parentRequest` : NULL `getParentRequest()`
* `resolver` : Silex\ServiceControllerResolver
* `route_class` : string
* `route_factory` : Silex\Route
 * `condition` : string `getCondition()`
 * `defaults` : array `getDefaults()`
 * `host` : string `getHost()`
 * `methods` : array `getMethods()`
 * `options` : array `getOptions()`
 * `path` : string `getPath()`
 * `pattern` : string `getPattern()`
 * `requirements` : array `getRequirements()`
 * `schemes` : array `getSchemes()`
* `routes` : Symfony\Component\Routing\RouteCollection
 * `iterator` : object `getIterator()`
 * `resources` : array `getResources()`
* `security` : Symfony\Component\Security\Core\SecurityContext
 * `token` : object `getToken()`
* `security.access_listener` : Symfony\Component\Security\Http\Firewall\AccessListener
* `security.access_manager` : Symfony\Component\Security\Core\Authorization\AccessDecisionManager
* `security.access_map` : Symfony\Component\Security\Http\AccessMap
* `security.access_rules` : array
* `security.authentication.failure_handler._proto` : Closure
* `security.authentication.failure_handler.admin` : Symfony\Component\Security\Http\Authentication\DefaultAuthenticationFailureHandler
 * `options` : array `getOptions()`
* `security.authentication.failure_handler.customer` : Symfony\Component\Security\Http\Authentication\DefaultAuthenticationFailureHandler
 * `options` : array `getOptions()`
* `security.authentication.logout_handler._proto` : Closure
* `security.authentication.logout_handler.admin` : Symfony\Component\Security\Http\Logout\DefaultLogoutSuccessHandler
* `security.authentication.logout_handler.customer` : Symfony\Component\Security\Http\Logout\DefaultLogoutSuccessHandler
* `security.authentication.success_handler._proto` : Closure
* `security.authentication.success_handler.admin` : Symfony\Component\Security\Http\Authentication\DefaultAuthenticationSuccessHandler
 * `options` : array `getOptions()`
 * `providerKey` : string `getProviderKey()`
* `security.authentication.success_handler.customer` : Symfony\Component\Security\Http\Authentication\DefaultAuthenticationSuccessHandler
 * `options` : array `getOptions()`
 * `providerKey` : string `getProviderKey()`
* `security.authentication_listener.admin.anonymous` : Symfony\Component\Security\Http\Firewall\AnonymousAuthenticationListener
* `security.authentication_listener.admin.form` : Symfony\Component\Security\Http\Firewall\UsernamePasswordFormAuthenticationListener
* `security.authentication_listener.admin.logout` : Symfony\Component\Security\Http\Firewall\LogoutListener
* `security.authentication_listener.anonymous._proto` : Closure
* `security.authentication_listener.customer.anonymous` : Symfony\Component\Security\Http\Firewall\AnonymousAuthenticationListener
* `security.authentication_listener.customer.form` : Symfony\Component\Security\Http\Firewall\UsernamePasswordFormAuthenticationListener
* `security.authentication_listener.customer.logout` : Symfony\Component\Security\Http\Firewall\LogoutListener
* `security.authentication_listener.factory.anonymous` : Closure
* `security.authentication_listener.factory.form` : Closure
* `security.authentication_listener.factory.http` : Closure
* `security.authentication_listener.factory.logout` : Closure
* `security.authentication_listener.factory.pre_auth` : Closure
* `security.authentication_listener.factory.remember_me` : Closure
* `security.authentication_listener.form._proto` : Closure
* `security.authentication_listener.http._proto` : Closure
* `security.authentication_listener.logout._proto` : Closure
* `security.authentication_listener.switch_user._proto` : Closure
* `security.authentication_manager` : Symfony\Component\Security\Core\Authentication\AuthenticationProviderManager
* `security.authentication_provider.admin.anonymous` : Symfony\Component\Security\Core\Authentication\Provider\AnonymousAuthenticationProvider
* `security.authentication_provider.admin.dao` : Symfony\Component\Security\Core\Authentication\Provider\DaoAuthenticationProvider
* `security.authentication_provider.anonymous._proto` : Closure
* `security.authentication_provider.customer.anonymous` : Symfony\Component\Security\Core\Authentication\Provider\AnonymousAuthenticationProvider
* `security.authentication_provider.customer.dao` : Symfony\Component\Security\Core\Authentication\Provider\DaoAuthenticationProvider
* `security.authentication_provider.dao._proto` : Closure
* `security.authentication_providers` : array
* `security.channel_listener` : Symfony\Component\Security\Http\Firewall\ChannelListener
* `security.context_listener._proto` : Closure
* `security.context_listener.admin` : Symfony\Component\Security\Http\Firewall\ContextListener
* `security.context_listener.customer` : Symfony\Component\Security\Http\Firewall\ContextListener
* `security.encoder.digest` : Symfony\Component\Security\Core\Encoder\MessageDigestPasswordEncoder
* `security.encoder_factory` : Symfony\Component\Security\Core\Encoder\EncoderFactory
* `security.entry_point.admin.form` : Symfony\Component\Security\Http\EntryPoint\FormAuthenticationEntryPoint
* `security.entry_point.customer.form` : Symfony\Component\Security\Http\EntryPoint\FormAuthenticationEntryPoint
* `security.entry_point.form._proto` : Closure
* `security.entry_point.http._proto` : Closure
* `security.exception_listener._proto` : Closure
* `security.exception_listener.admin` : Symfony\Component\Security\Http\Firewall\ExceptionListener
* `security.exception_listener.customer` : Symfony\Component\Security\Http\Firewall\ExceptionListener
* `security.firewall` : Symfony\Component\Security\Http\Firewall
 * `subscribedEvents` : array `getSubscribedEvents()`
* `security.firewall_map` : Symfony\Component\Security\Http\FirewallMap
* `security.firewalls` : array
* `security.hide_user_not_found` : boolean
* `security.http_utils` : Symfony\Component\Security\Http\HttpUtils
* `security.last_error` : Closure
* `security.role_hierarchy` : array
* `security.session_strategy` : Symfony\Component\Security\Http\Session\SessionAuthenticationStrategy
* `security.trust_resolver` : Symfony\Component\Security\Core\Authentication\AuthenticationTrustResolver
* `security.user_checker` : Symfony\Component\Security\Core\User\UserChecker
* `security.user_provider.admin` : Eccube\Repository\MemberRepository
 * `className` : string `getClassName()`
* `security.user_provider.customer` : Eccube\Repository\CustomerRepository
 * `className` : string `getClassName()`
 * `resetPassword` : string `getResetPassword()`
* `security.user_provider.inmemory._proto` : Closure
* `security.validator.user_password_validator` : Symfony\Component\Security\Core\Validator\Constraints\UserPasswordValidator
* `security.voters` : array
* `session` : Symfony\Component\HttpFoundation\Session\Session
 * `flashBag` : object `getFlashBag()`
 * `id` : string `getId()`
 * `iterator` : object `getIterator()`
 * `metadataBag` : object `getMetadataBag()`
 * `name` : string `getName()`
 * `started` : boolean `isStarted()`
* `session.default_locale` : string
* `session.storage` : Symfony\Component\HttpFoundation\Session\Storage\NativeSessionStorage
 * `id` : string `getId()`
 * `metadataBag` : object `getMetadataBag()`
 * `name` : string `getName()`
 * `saveHandler` : object `getSaveHandler()`
 * `started` : boolean `isStarted()`
* `session.storage.handler` : Symfony\Component\HttpFoundation\Session\Storage\Handler\NativeFileSessionHandler
* `session.storage.native` : Symfony\Component\HttpFoundation\Session\Storage\NativeSessionStorage
 * `id` : string `getId()`
 * `metadataBag` : object `getMetadataBag()`
 * `name` : string `getName()`
 * `saveHandler` : object `getSaveHandler()`
 * `started` : boolean `isStarted()`
* `session.storage.options` : array
* `session.storage.save_path` : string
* `session.storage.test` : Symfony\Component\HttpFoundation\Session\Storage\MockFileSessionStorage
 * `id` : string `getId()`
 * `metadataBag` : object `getMetadataBag()`
 * `name` : string `getName()`
 * `started` : boolean `isStarted()`
* `session.test` : boolean
* `stopwatch` : Symfony\Component\Stopwatch\Stopwatch
 * `sections` : array `getSections()`
* `swiftmailer.options` : array
* `swiftmailer.spool` : Swift_MemorySpool
 * `started` : boolean `isStarted()`
* `swiftmailer.spooltransport` : Swift_Transport_SpoolTransport
 * `spool` : object `getSpool()`
 * `started` : boolean `isStarted()`
* `swiftmailer.transport` : Swift_MailTransport
 * `extraParams` : string `getExtraParams()`
 * `started` : boolean `isStarted()`
* `swiftmailer.transport.authhandler` : Swift_Transport_Esmtp_AuthHandler
 * `authMode` : NULL `getAuthMode()`
 * `authenticators` : array `getAuthenticators()`
 * `handledKeyword` : string `getHandledKeyword()`
 * `mailParams` : array `getMailParams()`
 * `password` : NULL `getPassword()`
 * `rcptParams` : array `getRcptParams()`
 * `username` : NULL `getUsername()`
* `swiftmailer.transport.buffer` : Swift_Transport_StreamBuffer
* `swiftmailer.transport.eventdispatcher` : Swift_Events_SimpleEventDispatcher
* `swiftmailer.use_spool` : boolean
* `translator` : Silex\Translator
 * `fallbackLocales` : array `getFallbackLocales()`
 * `locale` : string `getLocale()`
* `translator.domains` : array
* `translator.message_selector` : Symfony\Component\Translation\MessageSelector
* `twig` : Twig_Environment
 * `baseTemplateClass` : string `getBaseTemplateClass()`
 * `binaryOperators` : array `getBinaryOperators()`
 * `cache` : string `getCache()`
 * `charset` : string `getCharset()`
 * `compiler` : object `getCompiler()`
 * `extensions` : array `getExtensions()`
 * `filters` : array `getFilters()`
 * `functions` : array `getFunctions()`
 * `globals` : array `getGlobals()`
 * `lexer` : object `getLexer()`
 * `loader` : object `getLoader()`
 * `nodeVisitors` : array `getNodeVisitors()`
 * `parser` : object `getParser()`
 * `tags` : array `getTags()`
 * `templateClassPrefix` : string `getTemplateClassPrefix()`
 * `tests` : array `getTests()`
 * `tokenParsers` : object `getTokenParsers()`
 * `unaryOperators` : array `getUnaryOperators()`
 * `autoReload` : boolean `isAutoReload()`
 * `debug` : boolean `isDebug()`
 * `strictVariables` : boolean `isStrictVariables()`
* `twig.form.engine` : Symfony\Bridge\Twig\Form\TwigRendererEngine
* `twig.form.renderer` : Symfony\Bridge\Twig\Form\TwigRenderer
 * `engine` : object `getEngine()`
* `twig.form.templates` : array
* `twig.loader` : Twig_Loader_Chain
* `twig.loader.array` : Twig_Loader_Array
* `twig.loader.filesystem` : Twig_Loader_Filesystem
 * `namespaces` : array `getNamespaces()`
* `twig.options` : array
* `twig.path` : array
* `twig.templates` : array
* `url_generator` : Symfony\Component\Routing\Generator\UrlGenerator
 * `context` : object `getContext()`
 * `strictRequirements` : boolean `isStrictRequirements()`
* `url_matcher` : Silex\RedirectableUrlMatcher
 * `context` : object `getContext()`
* `user` : string
* `validator` : Symfony\Component\Validator\Validator
 * `metadataFactory` : object `getMetadataFactory()`
* `validator.mapping.class_metadata_factory` : Symfony\Component\Validator\Mapping\ClassMetadataFactory
* `validator.object_initializers` : array
* `validator.validator_factory` : Silex\ConstraintValidatorFactory
* `validator.validator_service_ids` : array
* `view` : Eccube\Service\ViewService
* `web_profiler.controller.exception` : Symfony\Bundle\WebProfilerBundle\Controller\ExceptionController
* `web_profiler.controller.profiler` : Symfony\Bundle\WebProfilerBundle\Controller\ProfilerController
* `web_profiler.controller.router` : Symfony\Bundle\WebProfilerBundle\Controller\RouterController
* `web_profiler.debug_toolbar.enable` : boolean
* `web_profiler.debug_toolbar.intercept_redirects` : boolean
* `web_profiler.debug_toolbar.position` : string
* `web_profiler.toolbar.listener` : Symfony\Bundle\WebProfilerBundle\EventListener\WebDebugToolbarListener
 * `subscribedEvents` : array `getSubscribedEvents()`
 * `enabled` : boolean `isEnabled()`