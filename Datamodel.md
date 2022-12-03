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
    SESSIONCLIENT {
        string ClientId
        int SessionId
    }
    CLIENTSCOPE {
        string ClientId
        int ScopeId
    }
    CONSENTEDGRANTCLAIM {
        int ConsentGrantId
        int ConsentedClaimsId
    }
    CONSENTEDGRANTSCOPE {
        int ConsentGrantId
        int ConsentedScopeId
    }
    CONSENTGRANT {
        int Id
        datetime2 IssuedAt
        datetime2 Updated
        string ClientId
        int UserId
    }
    CONTACT {
        int Id
        string Email
    }
    GRANTTYPE {
        int Id
        string Name
    }
    CLAIM {
        int Id
        string Name
    }
    CLIENTCONTACT {
        string ClientId
        int ContactId
    }
    CLIENTGRANTTYPE {
        string ClientId
        int GrantTypeId
    }
    CLIENTRESPONSETYPE {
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
    RESPONSETYPE {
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
    RESOURCESCOPE {
        int ResourceId
        int ScopeId
    }
    SCOPE {
        int Id
        string Name
    }
    AUTHORIZATIONGRANT {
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

    RESOURCE ||--o{ RESOURCESCOPE : contains

    USER ||--o| SESSION : contains

    CONTACT ||--o{ CLIENTCONTACT : contains

    AUTHORIZATIONGRANT }|--|| SESSION : contains
    AUTHORIZATIONGRANT }o--|| CLIENT : contains

    CLIENT ||--|{ REDIRECTURI : contains
    CLIENT ||--|{ CLIENTRESPONSETYPE : contains
    CLIENT ||--|{ CLIENTGRANTTYPE : contains
    CLIENT ||--o{ CLIENTCONTACT : contains
    CLIENT ||--o{ SESSIONCLIENT : contains
    CLIENT ||--o{ CLIENTSCOPE : contains

    CLIENTRESPONSETYPE }|--|| RESPONSETYPE : contains

    CLIENTGRANTTYPE }|--|| GRANTTYPE : contains

    CONSENTGRANT ||--o{ CONSENTEDGRANTCLAIM : contains
    CONSENTGRANT ||--|{ CONSENTEDGRANTSCOPE : contains

    CLAIM ||--o{ CONSENTEDGRANTCLAIM : contains

    SCOPE ||--o{ CONSENTEDGRANTSCOPE : contains
    SCOPE ||--o{ CLIENTSCOPE : contains
    SCOPE ||--o{ RESOURCESCOPE : contains

```