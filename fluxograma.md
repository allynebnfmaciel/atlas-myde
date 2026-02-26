# Fluxograma (Mermaid)

```mermaid
flowchart TD
    A[Router] --> B[Welcome]
    B --> C[Validar CPF/CNPJ]
    C --> D{Documento válido?}
    D -- Não --> C
    D -- Sim --> E[Consultar API]
    E --> F{Cliente existe?}
    F -- Sim --> G[Sucesso]
    F -- Não --> H[IA Coleta]
    H --> I[Cadastrar API]
    I --> J{Cadastro ok?}
    J -- Sim --> G
    J -- Não --> K[Cascata]
    K --> L[Humano]
    G --> M[Finalização]
```
