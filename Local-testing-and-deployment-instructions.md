# User Manual for Deploying Identify-App

## Frontend Deployment

### Setting Up the Environment
You will need two environment files for the frontend: `.env.local` for local development and `.env.production` for production deployment. Each environment file must define the following variable:

```
NEXT_PUBLIC_API_URL=<API_ENDPOINT>
```

Replace `<API_ENDPOINT>` with the base URL of your backend API. For local development, this is typically `http://localhost:<PORT>` (e.g., `http://localhost:8080`). For production, this should be the URL of your deployed backend, such as `https://api.example.com`.

### Running the Frontend Locally
To run the frontend locally, first install the dependencies by executing the following command:

```
npm install
```

Start the development server using the command:

```
npm run dev
```

Once the server is running, open your browser and navigate to the displayed URL, such as `http://localhost:3000`.

### Building and Deploying for Production
To prepare the frontend for production, build the project by running:

```
npm run build
```

After the build process is complete, start the production server using:

```
npm start
```

Ensure that the `.env.production` file is correctly configured with your production API URL before deploying.

## Backend Deployment

### Setting Up the Environment
For the backend, you need environment variables defined for both local and production deployments.

For local development, create a `env.properties` file in your backend project directory with the following variables:

```
DB_DATABASE=<DATABASE_NAME>
DB_USER=<DATABASE_USERNAME>
DB_PASSWORD=<DATABASE_PASSWORD>
JWT_SECRET=<JWT_SECRET_KEY>
GOOGLE_CLOUD_BUCKET=<BUCKET_NAME>
```

Replace `<DATABASE_NAME>`, `<DATABASE_USERNAME>`, and `<DATABASE_PASSWORD>` with your local database credentials. Replace `<JWT_SECRET_KEY>` with a secret key for JWT token generation and `<BUCKET_NAME>` with the name of your Google Cloud bucket for local file uploads.

For production deployment, create a `.env` file in root folder where `deploy.sh` resides with these variables:

```
DB_DATABASE=<DATABASE_NAME>
DB_USER=<DATABASE_USERNAME>
DB_PASSWORD=<DATABASE_PASSWORD>
JWT_SECRET=<JWT_SECRET_KEY>
GOOGLE_CLOUD_BUCKET=<BUCKET_NAME>
GOOGLE_CLOUD_PROJECT=<PROJECT_ID>
```

Replace `<PROJECT_ID>` with your Google Cloud project ID.

### Google Cloud Storage Credentials
For both local and production, create a JSON file containing your Google Cloud Storage service account credentials. Obtain the credentials file from the Google Cloud Console and place it in the `src/main/resources` directory of your backend project.

### Running the Backend Locally
Install the necessary dependencies by running:

```
mvn install
```

Start the backend server with the following command:

```
mvn spring-boot:run
```

The server will start on the configured port, typically accessible at `http://localhost:8080`.

### Building and Deploying for Production
To build the backend, execute:

```
mvn package
```

This command creates a .jar file which will be used in `deploy.sh` file. Configure this file for your own deployment. This file will read through your environment variables and create a docker image and deploy these images to Google Cloud Run.

## Database Setup

For local development, set up a PostgreSQL or MySQL database using the credentials specified in your `.env.local` file. I've used a container created from latest postgres image. For production you need to create a Google Cloud SQL instance and append it to appropriate part in `deploy.sh` for backend to make this connection.

## File Uploads

Configure the Google Cloud bucket as specified in your environment variables. Ensure that your backend has the required permissions to access the bucket using the credentials JSON file in production.

## Final Testing

Test the deployment locally by accessing the frontend and backend URLs. Verify that file uploads, API interactions, and database operations are working as expected. For production, ensure HTTPS and CORS are configured and test all functionalities end-to-end to confirm a successful deployment.
