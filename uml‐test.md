classDiagram
    class Medico {
        - String nome
        - String cpf
        - String especialidade
        - String crm
        + Medico(String nome, String cpf, String especialidade, String crm)
        + getters
    }

    class Paciente {
        - String nome
        - String cpf
        - Endereco endereco
        + Paciente(String nome, String cpf, String ruaEndereco, Cidade cidade)
        + getters
    }

    class Endereco {
        - String rua
        - Cidade cidade
        + Endereco(String rua, Cidade cidade)
        + getters
    }

    class Cidade {
        - String nome
        - String uf
        + Cidade(String nome, String uf)
        + getters
    }

    class Consulta {
        - String dataConsulta
        - String horario
        - Medico medico
        - Paciente paciente
        - Prioridade prioridade
        + Consulta(String dataConsulta, String horario, Medico medico, Paciente paciente, Prioridade prioridade)
        + getters
    }

    class Prioridade {
        <<enumeration>>
        ALTA
        MEDIA
        BAIXA
    }

    Medico "1" --> "0..*" Consulta : "realiza"
    Paciente "1" --> "0..*" Consulta : "participa"
    Consulta --> Prioridade : "define"
    Paciente "1" *--> "1" Endereco : "possui"
    Endereco "1" --> "1" Cidade : "localizado em"