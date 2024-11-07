# Backend Third-Party Modules

This document provides an overview of the most important third-party modules used in the backend of the Buzzaar project. Each library is essential for building, securing, and maintaining the functionality of the platform.

## General Dependencies

### 1. Django
- **Description**: The main web framework used for building the Buzzaar platform.
- **Link**: [Official Documentation](https://www.djangoproject.com/)

### 2. Django REST Framework (DRF)
- **Description**: A powerful toolkit for building Web APIs in Django.
- **Link**: [Official Documentation](https://www.django-rest-framework.org/)

### 3. drf-spectacular
- **Description**: A library to generate OpenAPI 3 schemas for Django REST Framework, useful for API documentation.
- **Link**: [GitHub Repository](https://github.com/tfranzel/drf-spectacular)

### 4. Django Allauth
- **Description**: An integrated set of Django applications for authentication, registration, and account management.
- **Link**: [GitHub Repository](https://github.com/pennersr/django-allauth)

### 5. Django CORS Headers
- **Description**: A Django app for handling Cross-Origin Resource Sharing (CORS), essential for secure API access.
- **Link**: [GitHub Repository](https://github.com/adamchainz/django-cors-headers)

### 6. Django Environ
- **Description**: Simplifies working with environment variables, making configuration easier and more secure.
- **Link**: [GitHub Repository](https://github.com/joke2k/django-environ)

### 7. Django Storages
- **Description**: A collection of storage backends for Django, supporting cloud services like AWS S3 for media and static files.
- **Link**: [GitHub Repository](https://github.com/jschneier/django-storages)

### 8. Django OAuth Toolkit
- **Description**: Provides OAuth2 capabilities for Django, helping secure API access.
- **Link**: [GitHub Repository](https://github.com/jazzband/django-oauth-toolkit)

### 9. Django Stripe Payments
- **Description**: A library for integrating Stripe payments within Django, used for handling transactions.
- **Link**: [GitHub Repository](https://github.com/VincentRPS/django-stripe-payments)

### 10. djangorestframework-simplejwt
- **Description**: Provides JSON Web Token (JWT) authentication for Django REST Framework.
- **Link**: [GitHub Repository](https://github.com/jazzband/djangorestframework-simplejwt)

### 11. dj-rest-auth
- **Description**: Provides a set of REST API endpoints for user authentication, such as login, logout, and password reset.
- **Link**: [GitHub Repository](https://github.com/iMerica/dj-rest-auth)

## Development Dependencies

### 1. Django Debug Toolbar
- **Description**: A configurable set of panels that display debug information about the current request/response.
- **Link**: [GitHub Repository](https://github.com/jazzband/django-debug-toolbar)

### 2. Django Extensions
- **Description**: A collection of useful extensions for the Django framework, including management commands.
- **Link**: [GitHub Repository](https://github.com/django-extensions/django-extensions)

### 3. Django Stubs
- **Description**: Type hints for Django, improving code quality and developer experience.
- **Link**: [GitHub Repository](https://github.com/typeddjango/django-stubs)

### 4. Factory Boy
- **Description**: A test fixture replacement that makes it easy to create test data for Django apps.
- **Link**: [GitHub Repository](https://github.com/FactoryBoy/factory_boy)

### 5. Faker
- **Description**: A library for generating fake data, useful for populating test databases.
- **Link**: [GitHub Repository](https://github.com/joke2k/faker)

### 6. Pytest
- **Description**: A framework that makes building simple and scalable test cases easy.
- **Link**: [Official Documentation](https://docs.pytest.org/)

### 7. Pytest-Django
- **Description**: A plugin for pytest that provides a set of useful tools for testing Django applications.
- **Link**: [GitHub Repository](https://github.com/pytest-dev/pytest-django)