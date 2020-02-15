# Authorization of application

Application currently MojeID OpeinID Connect provider, to authorize user.

## OIDC Provisioning

Because MojeID doesn't support custom schemes and refresh tokens (in free version) there is created layer of OIDC provisioning.  
The layer lays in PHP server implementation and creates custom OIDC provider, that uses for authentication MojeID.

![OIDC sequence diagram](OIDC-flow.svg)
