```mermaid
erDiagram
    CLIENT {
        int Id
        string SecretHash
        ClientType ClientType
        ClientProfile ClientProfile
        RedirectUri[] RedirectUris
        Grants[] Grants
        Scopes[] Scopes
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
        Client[] Clients
    }
    JWK {
        long KeyId
        DateTime CreatedTimeStamp
        byte[] PrivateKey
        byte[] Modulus
        byte[] Exponent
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
        Scope[] Scopes 
    }
    SCOPE {
        int Id
        string Name
        Resource[] Resources
        Client[] Clients
    }
    TOKEN {
        long KeyId
        TokenType TokenType
        string Value
        DateTime? RevokedAt
        User? RevokedBy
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
        string? MiddleName
        string? NickName
        string? Gender
        DateTime Birthdate
        string Locale
    }

    CLIENT }|--|| CLIENTPROFILE : has
    CLIENT }|--|| CLIENTTYPE : has
    CLIENT }|--|{ GRANT : use
    CLIENT }|--|{ SCOPE : use
    CLIENT ||--|{ REDIRECTURI : has

    
```