# API DOCUMENTATION <img src="https://keenethics.com/wp-content/uploads/2022/01/rest-api-1.svg" width="100" align="right">

Welcome to the API documentation for the *`PayUnionPro`* project. This document provides a comprehensive guide to the API endpoints and how to interact with them. Please follow the guidelines below to make the most of this documentation.

![Docker Image](https://media.geeksforgeeks.org/wp-content/cdn-uploads/20230630120346/What-is-REST-API.png)

## Base URL

The base URL for all API endpoints is: http://localhost:5000 (or the URL you specified during installation).

## Authentication

This API requires user authentication via JSON Web Tokens (JWT). To access protected routes, include the JWT token in the Authorization header as follows:

```plaintext
Authorization: Bearer YOUR_JWT_TOKEN
```

## How to Use the API

To interact with the API, append endpoints to the base URL. Here are key examples:

- To access version 1 of the API: **`http://localhost:5000`**


### Example

For instance, assuming the base URL is [http://localhost:3000](http://localhost:3000), the process of accessing the user-related endpoint can be illustrated as follows:

- **Example**: **_`Base URL`/API/Endpoint**
- **Final URL**: **`http://localhost:5000/endpoint`**

**Note :** For a comprehensive list of available endpoints and their functionalities, please navigate to: _**[API ENDPOINTS](#api-endpoints)**_

## API Endpoints

**This structure simplifies navigation through the API and ensures clarity when constructing URLs for specific functionalities.**

> [http://localhost:5000/endpoint](http://localhost:5000)

You can seamlessly switch the example endpoint for various functionalities:

- To access Apartement: **`/Apartement`**
- To interact with orders: **`/Clients`**

**Note :** Explore further by switching the **`endpoint`** for different functionalities.

### Users

| Endpoint       | HTTP Method | Description         | Request Body                    | Response                 | Access Control           |
| -------------- | ----------- | ------------------- | ------------------------------- | ------------------------ | ------------------------ 
| `/user`        | POST        | Add a new user      | User object                     | Newly created user       | Public                   
| `/user/:id`    | DELETE      | Delete a user       | User ID                         | Confirmation of deletion | Authenticated users only 
| `/user/:id`    | GET         | Get a user by ID    | N/A                             | User object              | Public                   

### Apartement

| Endpoint         | HTTP Method | Description         | Request Body                     | Response                 | Access Control |
| -----------------| ----------- | --------------------| -------------------------------- | ------------------------ | -------------- |
| `/apartement`    | GET         | Get all apartement  | N/A                              | Array of all brands      | Public         |
| `/apartement`    | POST        | Add a new apartement| apartement object                | Newly created apartement | Manager only   |
| `/apartement/:id`| DELETE      | Delete a apartement | Brand ID                         | Confirmation of deletion | Manager only   |
| `/apartement/:id`| PUT         | updtae a brand by ID| N/A                              | Brand object             | Public         |

## Categories

| Endpoint          | HTTP Method | Description          | Request Body                        | Response                 | Access Control |
| ----------------- | ----------- | -------------------- | ----------------------------------- | ------------------------ | -------------- |
| `/payment`        | GET         | Get all payments     | N/A                                 | Array of all categories  | Public         |
| `/payment`        | POST        | Add a new category   | Category object                     | Newly created category   | Manager only   |
| `/payment:id`     | DELETE      | Delete a category    | Category ID                         | Confirmation of deletion | Manager only   |
| `/payment/:id`    | PUT         | Get a category by ID | N/A                                 | Category object          | Public         |

## Testing

- For testing purposes, you can use the provided test cases and use tools like Postman or cURL to interact with the API endpoints.

<br>

> For any questions or issues related to this API, please [contact the project maintainers](mailto:yhammani.dev@gmail.com).
