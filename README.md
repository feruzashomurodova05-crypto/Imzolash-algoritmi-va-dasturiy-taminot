# Imzolash-algoritmi-va-dasturiy-taminot
```mermaid
flowchart TD
    A[Start] --> B[keygen.py ishga tushadi]
    B --> C[RSA 2048 bit private/public key yaratish]
    C --> D[private.pem va public.pem fayllarga saqlash]

    D --> E[signer.py ishga tushadi]
    E --> F[private.pem ni o'qish]
    F --> G[Xabarni imzolash (RSA-PSS + SHA256)]
    G --> H[Imzoni Base64 ko'rinishda chiqarish]

    H --> I[verifier.py ishga tushadi]
    I --> J[public.pem ni o'qish]
    J --> K[Base64 imzoni qabul qilish]
    K --> L[Imzoni tekshirish]
    L --> M{Imzo to'g'rimi?}
    M -- Ha --> N[✔ Imzo to'g'ri]
    M -- Yo'q --> O[❌ Imzo noto'g'ri]
    N --> P[End]
    O --> P[End]

```
