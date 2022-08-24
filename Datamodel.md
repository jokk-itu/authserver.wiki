```mermaid
erDiagram
    CLIENT {
        int Id
        string SecretHash
        ClientType ClientType
        ClientProfile ClientProfile
        RedirectUris RedirectUris
        Grants Grants
        Scopes Scopes
    }
    CLIENTPROFILE {
        int Id
        string Name
    }
    CLIENTTYPE {
        int Id
        string Name
    }
    CODE {
        long Id
        bool IsReedemed
        CodeType CodeType
        string Value
        Client Client
    }
    CODETYPE {
        int Id
        string Name
    }
    GRANT {
        int Id
        string Name
        Clients Clients
    }
    JWK {
        long KeyId
        DateTime CreatedTimeStamp
        bytes PrivateKey
        bytes Modulus
        bytes Exponent
    }
    NONCE {
        long Id
        string Value
    }
    REDIRECTURI {
        int Id
        string Uri
        Client Client
    }
    RESOURCE {
        int Id
        string Name
        string Secret
        Scopes Scopes 
    }
    SCOPE {
        int Id
        string Name
        Resources Resources
        Clients Clients
    }
    TOKEN {
        long KeyId
        TokenType TokenType
        string Value
        DateTime RevokedAt
        User RevokedBy
    }
    TOKENTYPE {
        int Id
        string Name
    }
    USER {
        string Id
        string Address
        string Name
        string FamilyName
        string GivenName
        string MiddleName
        string NickName
        string Gender
        DateTime Birthdate
        string Locale
        string UserName
        string NormalizedUserName
        string Email
        string NormalizedEmail
        bool EmailConfirmed
        string PasswordHash
        string SecurityStamp
        string ConcurrencyStamp
        string PhoneNumber
        bool PhoneNumberConfirmed
        bool TwoFactorEnabled
        DateTime LockoutEnd
        bool LockoutEnabled
        int AccessFailedCount
        Roles Roles
    }
    ROLE {
        string Id
        string Name
        string NormalizedName
        string ConcurrencyStamp
        Users Users
    }
    USERTOKEN {
        string UserId
        string LoginProvider
        string Name
        string Value
    }
    ROLECLAIM {
        int Id
        string RoleId
        string ClaimType
        string ClaimValue
    }
    USERCLAIM {
        int Id
        string UserId
        string ClaimType
        string ClaimValue
    }
    USERLOGIN {
        string LoginProvider
        string ProviderKey
        string ProviderDisplayName
        string UserId
    }

    CLIENT }|--|| CLIENTPROFILE : has
    CLIENT }|--|| CLIENTTYPE : has
    CLIENT }|--|{ GRANT : use
    CLIENT }|--|{ SCOPE : use
    CLIENT ||--|{ REDIRECTURI : has
    CLIENT ||--|{ CODE : has
    
    CODE }|--|| CODETYPE : is

    TOKEN }|--|| TOKENTYPE : is
    TOKEN }|--o| USER : revoked

    RESOURCE }|--|{ SCOPE : has

    USER }|--|{ ROLE : has
    USER ||--|{ USERTOKEN : has
    USER ||--|{ USERCLAIM : has
    USER ||--|{ USERLOGIN : has

    ROLE ||--|{ ROLECLAIM : has
```