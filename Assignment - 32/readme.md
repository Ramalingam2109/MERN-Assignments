# Backend Assignment 5: Deploying Express Backend to Render

## Objective

The objective of this assignment is to deploy an Express backend to a platform and configure it to render with a specific route.

## Requirements

1. **Express Backend Setup:**

   - Create an Express backend with a route that renders content (e.g., HTML, JSON, or any other format).

   ```javascript
   const express = require("express");
   const app = express();
   const port = process.env.PORT || 3000;

   app.get("/render", (req, res) => {
     res.send("<h1>Welcome to the Rendered Page</h1>");
   });

   app.listen(port, () => {
     console.log(`Server running on port ${port}`);
   });
   ```

Note: If it's your older backend project, ensure to add the route and deployment instructions to your existing codebase to render.

## Submission Guidelines
- Include Live Render Backend Link in the Assignment Submission.