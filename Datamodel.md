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
        string Address
        string Name
        string FamilyName
        string GivenName
        string MiddleName
        string NickName
        string Gender
        DateTime Birthdate
        string Locale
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
```