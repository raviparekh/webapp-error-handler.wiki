Flask:

LOG = logging.Logger("TEST_APP")
app = Flask(__name__)
register_app_for_error_handling(app.wsgi_app, "TEST_APP", LOG)
app.config['PROPAGATE_EXCEPTIONS'] = True
app.run()


Django:

LOG = logging.Logger("TEST_APP")

application = register_app_for_error_handling(get_wsgi_application(), "TEST_APP", LOG)
