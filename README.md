# Full-Stack Java Example (React + Spring Boot) — JHipster

This repository demonstrates how to build a secure, production-ready full-stack application using React on the frontend and Spring Boot on the backend, scaffolded with JHipster.

For further reading, see these articles:

- [Full Stack Java with React, Spring Boot, and JHipster][blog]
- [Introducing Spring Native for JHipster: Serverless Full-Stack Made Easy][blog-spring-native]
- [Use GitHub Actions to Build GraalVM Native Images][blog-github-graalvm]

**Prerequisites**

- Node.js 14+
- Java 11+
- Docker Compose
- An Auth0 account (optional, for authentication)

Sections:

- Getting Started
- Links
- Help
- License

## Getting Started

Clone this repository and change into the project folder:

```bash
git clone https://github.com/oktadev/auth0-full-stack-java-example.git
cd auth0-full-stack-java-example
```

To enable Auth0-based authentication, create a `.auth0.env` file at the project root and provide your OIDC settings:

```shell
export SPRING_SECURITY_OAUTH2_CLIENT_PROVIDER_OIDC_ISSUER_URI=https://<your-auth0-domain>/
export SPRING_SECURITY_OAUTH2_CLIENT_REGISTRATION_OIDC_CLIENT_ID=<your-client-id>
export SPRING_SECURITY_OAUTH2_CLIENT_REGISTRATION_OIDC_CLIENT_SECRET=<your-client-secret>
export JHIPSTER_SECURITY_OAUTH2_AUDIENCE=https://<your-auth0-domain>/api/v2/
```

Replace the `<...>` placeholders with values from an Auth0 application you create.

### Create an OpenID Connect Application in Auth0

Sign in to Auth0 (or sign up) and create a new application. Choose `Regular Web Applications` and configure the settings:

- Allowed Callback URLs: `http://localhost:8080/login/oauth2/code/oidc`
- Allowed Logout URLs: `http://localhost:8080/`

Save the settings. Create roles such as `ROLE_ADMIN` and `ROLE_USER`, then add a user and assign the roles. Ensure the user's email is verified.

To include role information in tokens, add a rule under **Auth Pipeline** → **Rules**. Use an `Empty rule` template and replace its script with the snippet below to add roles under a namespaced claim:

```js
function(user, context, callback) {
  user.preferred_username = user.email;
  const roles = (context.authorization || {}).roles;

  function prepareCustomClaimKey(claim) {
    return `https://www.jhipster.tech/${claim}`;
  }

  const rolesClaim = prepareCustomClaimKey('roles');

  if (context.idToken) {
    context.idToken[rolesClaim] = roles;
  }

  if (context.accessToken) {
    context.accessToken[rolesClaim] = roles;
  }

  callback(null, user, context);
}
```

This adds a roles claim that the backend maps to Spring Security authorities.

### Run the Application

Load your `.auth0.env` values and start the app:

```bash
source .auth0.env
./mvnw
```

Open `http://localhost:8080` in a browser and sign in to use the application.

## Links

Key technologies used in this example:

- [JHipster](https://www.jhipster.tech)
- [Spring Boot](https://spring.io/projects/spring-boot)
- [Spring Security](https://spring.io/projects/spring-security)

## Help

Questions or issues? Leave a comment on the [blog post][blog].

## License

Apache 2.0 — see [LICENSE](LICENSE).

[blog]: https://auth0.com/blog/full-stack-java-with-react-spring-boot-and-jhipster/
[blog-spring-native]: https://developer.okta.com/blog/2022/03/03/spring-native-jhipster
[blog-github-graalvm]: https://developer.okta.com/blog/2022/04/22/github-actions-graalvm
