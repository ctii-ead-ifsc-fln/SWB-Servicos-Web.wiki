@startuml
'configuações de tamanho da imagem
skinparam layout grid
scale 1.0
skinparam classWidth 250
skinparam classHeight 150

' Configuração para estilo de visibilidade textual
' set namespaceSeparator none
skinparam classAttributeIconSize 0

class Medico {
    - nome : String
    - cpf : String
    - especialidade : String
    - crm : String
    '+ Medico(String nome, String cpf, String especialidade, String crm)
    '+ getters()
    + adicionar(Consulta consulta):void
}

class Paciente {
    - nome : String
    - cpf : String
    '+ Paciente(String nome, String cpf, String ruaEndereco, Cidade cidade)
    '+ getters()
}

class Endereco {
    - rua : String
    '+ Endereco(String rua, Cidade cidade)
    '+ getters()
}

class Cidade {
    - nome : String
    - uf : String
    '+ Cidade(String nome, String uf)
    '+ getters()
}

class Consulta {
    - dataConsulta : String
    - horario : String
    '+ Consulta(String dataConsulta, String horario, Medico medico, Paciente paciente, Prioridade prioridade)
    '+ getters()
}

enum Prioridade {
    ALTA
    MEDIA
    BAIXA
}

Medico "1" -- "consultas 0..*" Consulta : " realiza"
Consulta "0..*" --> "1" Paciente : " atende"
Consulta --> Prioridade : " define"
Paciente "1" *--> "1" Endereco : " possui"
Endereco "1" --> "1" Cidade : " localizado em"
@enduml