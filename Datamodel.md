```mermaid
erDiagram
    CLIENT {
        string Id PK
        string Name
        string Secret
        string TosUri
        string PolicyUri
        string ClientUri
        string LogoUri
        string InitiateLoginUri
        long DefaultMaxAge
        string ApplicationType
        string TokenEndpointAuthMethod
        string SubjectType
    }
    SESSION {
        string Id PK
        bool IsRevoked
    }
    SESSIONCLIENT {
        string ClientId PK, FK
        string SessionId PK, FK
    }
    CLIENTSCOPE {
        string ClientId PK, FK
        int ScopeId PK, FK
    }
    CONSENTEDGRANTCLAIM {
        int ConsentGrantId PK, FK
        int ConsentedClaimsId PK, FK
    }
    CONSENTEDGRANTSCOPE {
        int ConsentGrantId PK, FK
        int ConsentedScopeId PK, FK
    }
    CONSENTGRANT {
        int Id PK
        datetime Updated
        string ClientId FK
        int UserId FK
    }
    CONTACT {
        int Id PK
        string Email
    }
    GRANTTYPE {
        int Id PK
        string Name
    }
    CLAIM {
        int Id PK
        string Name
    }
    CLIENTCONTACT {
        string ClientId PK, FK
        int ContactId PK, FK
    }
    CLIENTGRANTTYPE {
        string ClientId PK, FK
        int GrantTypeId PK, FK
    }
    CLIENTRESPONSETYPE {
        string ClientId PK, FK
        int ResponseTypeId PK, FK
    }
    JWK {
        long KeyId PK
        datetime CreatedTimeStamp
        bytes PrivateKey
        bytes Modulus
        bytes Exponent
    }
    RESPONSETYPE {
        int Id PK
        string Name
    }
    REDIRECTURI {
        int Id PK
        string Uri
        string Type
        string ClientId FK
    }
    RESOURCE {
        string Id PK
        string Name
        string Secret
    }
    RESOURCESCOPE {
        int ResourceId PK, FK
        int ScopeId PK, FK
    }
    SCOPE {
        int Id PK
        string Name
    }
    AUTHORIZATIONCODE {
        string Id PK
        string Value
        bool IsRedeemed
        datetime IssuedAt
        datetime RedeemedAt
        string AuthorizationCodeGrantId FK
    }
    NONCE {
        string Id PK
        string Value
        string AuthorizationCodeGrantId FK
    }
    AUTHORIZATIONCODEGRANT {
        string Id PK
        datetime AuthTime
        bool IsRevoked
        string SessionId FK
        string ClientId FK
    }
    USER {
        string Id PK
        string UserName
        string Password
        string PhoneNumber
        string Email
        bool IsEmailVerified
        bool IsPhoneNumberVerified
        string Address
        string LastName
        string FirstName
        DateTime Birthdate
        string Locale
    }

    RESOURCE ||--o{ RESOURCESCOPE : ""

    CONTACT ||--o{ CLIENTCONTACT : ""

    USER ||--o{ CONSENTGRANT : ""
    USER ||--o{ SESSION : ""

    AUTHORIZATIONCODEGRANT }|--|| SESSION : ""
    AUTHORIZATIONCODEGRANT }o--|| CLIENT : ""
    AUTHORIZATIONCODEGRANT ||--|{ NONCE : ""
    AUTHORIZATIONCODEGRANT ||--|{ AUTHORIZATIONCODE : ""

    CLIENT ||--|{ REDIRECTURI : ""
    CLIENT ||--|{ CLIENTRESPONSETYPE : ""
    CLIENT ||--|{ CLIENTGRANTTYPE : ""
    CLIENT ||--o{ CLIENTCONTACT : ""
    CLIENT ||--o{ SESSIONCLIENT : ""
    CLIENT ||--o{ CLIENTSCOPE : ""

    CLIENTRESPONSETYPE }|--|| RESPONSETYPE : ""

    CLIENTGRANTTYPE }|--|| GRANTTYPE : ""

    CONSENTGRANT ||--o{ CONSENTEDGRANTCLAIM : ""
    CONSENTGRANT ||--|{ CONSENTEDGRANTSCOPE : ""

    CLAIM ||--o{ CONSENTEDGRANTCLAIM : ""

    SCOPE ||--o{ CONSENTEDGRANTSCOPE : ""
    SCOPE ||--o{ CLIENTSCOPE : ""
    SCOPE ||--o{ RESOURCESCOPE : ""
```