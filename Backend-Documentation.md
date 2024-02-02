# Database Schemas

The schemas for the database structure can be found [on Figma](https://www.figma.com/file/I9McFfaLu1RiiWp5IP3YjE/activist_public_designs?type=design&node-id=5377%3A33014&mode=design&t=vi0bjT6ERzRRij9i-1).

# Tech stack
Here are the main frameworks and libraries used, with links to their respective documentation:
- [Django](https://docs.djangoproject.com/en/5.0/)
- [Django REST Framework](https://www.django-rest-framework.org/tutorial/quickstart/)
- [PostgreSQL](https://www.postgresql.org/docs/) (planned)
- [Django CORS Headers](https://pypi.org/project/django-cors-headers/)

# Backend main structure

The backend is divided into 4 main applications contained in the homonymous folders: `authentication`, `content`, `entities`, and `events`.

- authentication: clearly deals with the user authentication process and the definition of related models;
- content: defines and manages the models for various types of content present on the platform (images, tasks, resources, etc.);
- entities: defines and manages the models for structured entities that make up the Activists ecosystem (organizations, groups, etc.);
- events: defines and manages the models related to everything revolving around event management on the platform.