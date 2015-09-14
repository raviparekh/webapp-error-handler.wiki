**Set up:**

**Flask:**

    LOG = logging.Logger("TEST_APP")
    app = Flask(__name__)
    app.config['PROPAGATE_EXCEPTIONS'] = True
    app.wsgi_app = register_app_for_error_handling(app.wsgi_app, "TEST_APP", LOG)
    app.run()


**Django:**

    LOG = logging.Logger("TEST_APP")
    application = register_app_for_error_handling(get_wsgi_application(), "TEST_APP", LOG)

**User Defined Logging Service:**

If there is a need to change the default logging level or add more specific behaviour when logging, a user defined logging service can be passed to the register_app_for_error_handling function.

    app.wsgi_app = register_app_for_error_handling(wsgi_app, app_name, app_logger, custom_logging_service=UserDefinedLoggingService):         

This logging service should implement an required interface (LoggingServiceInterface).

    class UserDefinedLoggingService(LoggingServiceInterface):
        pass


