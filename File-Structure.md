# Sever/
Directory for backend built in with Flask

* **config.py** -- Application settings
* **dataHelper.py** -- To help with database migration and testing (in the future, low priority right now)
* **requirements.txt** -- Filed used to install necessary dependencies
* **server.py** -- Entry point for starting the backend instance
* **_portal_**/**api.py** -- API endpoints
* **_portal_**/**app.py** -- Instantiate Flask app, enable CORS, and register API and database
* **_portal_**/**models.py** -- Data classes for the database

# Web/src
Directory for the frontend built with Vue and Bootstrap

* **App.vue** -- General layout of the application
* **main.js** -- Register Vue instance and extensions
* **_api_/index.js** -- Define axios-based rest api endpoints
* **_components_/** -- Directory for small or reusable Vue components
* **_router_/index.js** -- Where URLs for app are defined/mapped to components
* **_store_/index.js** -- For state management
* **_utils_/index.js** -- For implementing JWT authentication
* **_views_/** -- Directory for larger Vue components / structures

