1，第一步：
很多东西了解了它的数据结构，则相应的处理流畅自然就清楚了。
一个webserver的基本数据结构如下，参考dotweb：

	DotWeb struct {
		HttpServer       *HttpServer  // 关联着具体的http服务
		cache            cache.Cache  // 缓存
		OfflineServer    servers.Server
		Config           *config.Config // 配置文件
		Modules          []*HttpModule  // 具有的模块数组
		Middlewares      []Middleware   // 中间件数组。是一个接口。JWT鉴权，LOG日志模块都可以放在中间件
		ExceptionHandler ExceptionHandle  // 异常处理函数
		AppContext       *core.ItemContext // 上下文信息
	}
	//HttpModule定义
	HttpModule struct {
		Server *HttpServer // 也关联着具体的http服务，因为要用到，所以关联这个指针。
		//响应请求时作为 HTTP 执行管线链中的第一个事件发生
		OnBeginRequest func(*HttpContext)
		//响应请求时作为 HTTP 执行管线链中的最后一个事件发生。
		OnEndRequest func(*HttpContext)
	}

	//HttpServer定义
	HttpServer struct {
		router         Router // 路由，也是一个接口，可以使用任何其他的路由
		DotApp         *DotWeb // 关联着dotapp
		sessionManager *session.SessionManager // session 管理，session本质上存了用户信息
		lock_session   *sync.RWMutex
		pool           *pool
		ServerConfig   *config.ServerConfig
		SessionConfig  *config.SessionConfig
		binder         Binder // 绑定器，类似于ORM，比如通过post传参数，则接收时通过一个结构体来接收
		render         Renderer // 这是一个渲染器，模板
		offline        bool
		Features       *feature.Feature
	}

// Middleware middleware interface 中间件接口类型定义

        type Middleware interface {
	    Handle(ctx *HttpContext) error
	    SetNext(m Middleware)
	    Next(ctx *HttpContext) error
        }

        func InitRoute(server *dotweb.HttpServer) {
	     server.Router().GET("/", Index).Use(NewCustomJwt(server.DotApp)) // 可以指明在哪个路由里面指定Use具体的中间件
	     server.Router().GET("/Login", Login).Use(NewCustomJwt(server.DotApp))
	     server.Router().GET("/Logout", Logout)
        }