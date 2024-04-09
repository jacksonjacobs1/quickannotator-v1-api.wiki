## Endpoints

### 1. Get Favicon

**URL:** `/favicon.ico`

**Method:** GET

**Description:** Retrieves the favicon for the web application.

**Response:** Returns the favicon image.

### 2. Get Index
- **URL:** `/`
- **Method:** GET
- **Description:** Retrieves information about projects.
- **Response:** Renders HTML template with project information.

### 3. Get Image List
- **URL:** `/<project_name>/images`
- **Method:** GET
- **Description:** Retrieves a list of images for a specified project.
- **Parameters:**
  - `project_name`: Name of the project.
- **Response:** Renders HTML template with image list.

### 4. Get Sample Images
- **URL:** `/<project_name>/dataset/<type>`
- **Method:** GET
- **Description:** Retrieves sample images for a specified project and type.
- **Parameters:**
  - `project_name`: Name of the project.
  - `type`: Type of dataset.
- **Response:** Renders HTML template with sample images.

### 5. Plot Embed
- **URL:** `/<project_name>/embed`
- **Method:** GET
- **Description:** Plots patch embedding for a specified project.
- **Parameters:**
  - `project_name`: Name of the project.
- **Response:** Renders HTML template with plot embedding.

### 6. Get Annotation
- **URL:** `/<project_name>/<image_name>/annotation`
- **Method:** GET
- **Description:** Retrieves annotations for a specified image in a project.
- **Parameters:**
  - `project_name`: Name of the project.
  - `image_name`: Name of the image.
- **Response:** Renders HTML template with annotations.

### 7. Get Jobs
- **URL:** `/jobs` or `/<project_name>/jobs`
- **Method:** GET
- **Description:** Retrieves information about jobs.
- **Parameters:**
  - `project_name` (optional): Name of the project to filter jobs.
- **Response:** Renders HTML template with job information.