erDiagram
    USUARIO ||--o| CLIENTE : "es un"
    USUARIO ||--o| ADMINISTRADOR : "es un"
    
    CLINICA ||--|| AGENDA : "tiene"
    CLINICA ||--o{ CLIENTE : "atiende"
    CLINICA ||--o{ ADMINISTRADOR : "emplea"

    CLIENTE ||--|| HISTORIAL : "posee"
    CLIENTE ||--o{ CITA : "agenda"
    
    SERVICIO_ODONTOLOGICO ||--o{ CITA : "se realiza en"
    AGENDA ||--o{ CITA : "contiene"
    HISTORIAL ||--o{ CITA : "registra"

    USUARIO {
        int id PK
        string nombre
        string documento
        int numeroDocumento
        string direccion
        string contrasena
        string correo
    }

    CLIENTE {
        int id_usuario PK, FK
    }

    ADMINISTRADOR {
        int id_usuario PK, FK
    }

    CLINICA {
        int id PK
    }

    SERVICIO_ODONTOLOGICO {
        int id PK
        string nombre
        string descripcion
        double precio
    }

    CITA {
        int id PK
        date fecha
        time hora
        int id_cliente FK
        int id_servicio FK
        int id_agenda FK
    }

    AGENDA {
        int id PK
        int id_clinica FK
        string fechasDisponibles
    }

    HISTORIAL {
        int id PK
        string comentarios
        int id_cliente FK
    }