```mermaid
erDiagram
    CLIENT {
        string Id
        string Name
        string Secret
        string TosUri
        string PolicyUri
        string TokenEndpointAuthMethod
        string SubjectType
        string ApplicationType
    }
    SESSION {
        long Id
        long MaxAge
        datetime2 Created
        datetime2 Updated
    }
    SESSIONCLIENTS {
        string ClientId
        int SessionId
    }
    CLIENTSCOPES {
        string ClientId
        int ScopeId
    }
    CONSENTEDGRANTCLAIMS {
        int ConsentGrantId
        int ConsentedClaimsId
    }
    CONSENTEDGRANTSCOPES {
        int ConsentGrantId
        int ConsentedScopeId
    }
    CONSENTGRANTS {
        int Id
        datetime2 IssuedAt
        datetime2 Updated
        string ClientId
        int UserId
    }
    CONTACTS {
        int Id
        string Email
    }
    GRANTTYPES {
        int Id
        string Name
    }
    CLAIMS {
        int Id
        string Name
    }
    CLIENTCONTACTS {
        string ClientId
        int ContactId
    }
    CLIENTGRANTTYPES {
        string ClientId
        int GrantTypeId
    }
    CLIENTRESPONSETYPES {
        string ClientId
        int ResponseTypeId
    }
    JWK {
        long KeyId
        datetime2 CreatedTimeStamp
        bytes PrivateKey
        bytes Modulus
        bytes Exponent
    }
    RESPONSETYPES {
        int Id
        string Name
    }
    REDIRECTURI {
        int Id
        string Uri
        string ClientId
    }
    RESOURCE {
        int Id
        string Name
        string Secret
    }
    RESOURCESCOPES {
        int ResourceId
        int ScopeId
    }
    SCOPE {
        int Id
        string Name
    }
    AUTHORIZATIONGRANTS {
        int Id
        string Code
        string Nonce
        bool IsRedeemed
        int SessionId
        string ClientId
    }
    USER {
        string Id
        string Address
        string LastName
        string FirstName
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
        int SessionId
    }

    CLIENT }|--|{ GRANT : use
    CLIENT }|--|{ SCOPE : use
    CLIENT ||--|{ REDIRECTURI : has
    CLIENT ||--|{ CODE : has

    TOKEN }|--o| USER : revoked

    RESOURCE }|--|{ SCOPE : has
```