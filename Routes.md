The routes are setup in two files:

`server/authRoutes.js` - all routes related to authorization  
_auth routes are accessed using `/auth` ie:`http://127.0.0.1:3000/auth/github`_  
_auth routes are handled by the controllers in `server/controllers/userController.js`_ 

`server/routes.js` - all other routes  
_general routes are accessed using `/api` ie:`http://127.0.0.1:3000/api/resources`_  
_general routes are handled by the controllers in `server/controllers/resourceController.js`_ 