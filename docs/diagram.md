# Schemat przepływu aplikacji

```mermaid
graph TD
    A[Start aplikacji] --> B{Zalogowany?}
    B -- Nie --> C[Ekran Logowania]
    B -- Tak --> D[Pulpit / Lista Książek]
    D --> E[Dodaj nową książkę]
    D --> F[Szczegóły książki]
    F --> G[Oznacz jako pożyczoną]
    G --> H[Wybierz znajomego z kontaktów]
    H --> D