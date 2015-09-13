If there is a need to change the default logging level or add more specific behaviour when logging, a user defined logging service can be passed to the register_app_for_error_handling function.

app.wsgi_app = register_app_for_error_handling(wsgi_app, app_name, app_logger, custom_logging_service=UserDefinedLoggingService):

This logging service should implement an interface (LoggingServiceInterface).

class UserDefinedLoggingService(LoggingServiceInterface):
