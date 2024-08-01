'<div align="center">

# MedicAê

Roteiro para a especificação dos requesitos do sistema MedicAê.

<br>
<br>
<br>
<br>

## Autores


[@Luiz-Felipe-Trindade(desenvolvedor)](https://github.com/Luiz-Felipe-Trindade)

[@Vitor-Squina(Desenvolvedor)](https://github.com/VitorSquina)

[@J.C(JuliaC261)(desenvolvedora)](https://github.com/JuliaC261)

[@Gabriela Becker(gabibecker)(desenvolvedora)](https://github.com/gabibecker)

[@Amanda H(amandahenz)(desenvolvedora)](https://github.com/amandahenz)

[@arrosdose(desenvolvedor)](https://github.com/arrosdose)


</div>

# 1. INTRODUÇÃO
## 1.1 Resumo do Projeto

O MedicAê é um aplicativo projetado para ajudar os usuários a gerenciar seus tratamentos médicos. Os principais recursos incluem:

- Download do aplicativo
- Criação de conta
- Login
- Aceitação dos termos de uso
- Cadastro de medicamentos, horários e notificações
- Gerenciamento de tratamentos para dependentes
- Configuração de notificações personalizadas
- Acompanhamento da ingestão de medicamentos
- Opções de resposta "SIM" ou "NÃO"
- Desativação de alarmes

O usuário faz o download do aplicativo no seu dispositivo. O usuário cria uma conta no aplicativo. O usuário retorna a tela de login e efetua o login. O usuário concorda com nosso termos de uso. Se o usuário for utilizar o aplicativo para controle do seu próprio tratamento, ele realizará o cadastro dos medicamentos, horários e notificações. Caso o usuário seja responsável pelo gerenciamento do tratamento de outra pessoa, o mesmo realizará o cadastramento do perfil do dependente, e somente após, o usuário irá cadastrar o tratamento do mesmo, no tratamento o usuário cadastrará o tipo do medicamento, o tempo de espera entre cada dose, a quantia da dose, a duração do tratamento e o horário de uso da primeira dose. Logo após, o usuário irá cadastrar as configurações das notificações para cada medicamento, sendo estas, toques personalizados ou predefinidos, cores correspondentes a cada medicamento, formatos de notificações(área de notificações/pop-up) e o tempo para a resposta do usuário. Após finalizar todo o cadastramento o usuário fecha o aplicativo e aguarda o toque dos alarmes para a ingestão dos medicamentos. Quando o alarme tocar, o usuário terá duas opções de resposta, "SIM" ou "NÃO", que correspondem a ingestão do medicamento. Caso ingerido o usuário clica em "SIM", senão, o usuário clica em "NÃO". Caso o usuário tome o medicamento antes do alarme disparar, o mesmo terá a opção de desativar o toque do alarme previamente. E assim o ciclo continua até o final do tratamento do usuário.

## 1.2 Plataforma de Desenvolvimento
### Equipamento dos Desenvolvedores
- Processador: i5 10ª geração
- Memória RAM: 8 GB
- Armazenamento: 240 GB

### Ferramentas de Software
- Visual Studio Code (Front-end e Back-end)
- Android Studio (Desenvolvimento Mobile)
- MySQL (Banco de Dados)

## 1.3 Plataforma de Operação
- Dispositivos móveis Android ou iOS
- Requisitos do Dispositivo:
  - 2 GB de memória RAM
  - 8 GB de memória ROM
  - MediaTek MT6739

# 3. Perspectiva do Produto
## 3.1 Modos de Operação
O MedicAê suporta múltiplos modos de operação, incluindo back-end, front-end, mobile e stand-alone.

## 3.2 Requisitos de Adaptação ao Ambiente
O aplicativo deve cumprir as regulamentações legais e atender a requisitos específicos de ambientes críticos.

# 4. Funções do Produto
O MedicAê oferece as seguintes funções:

### PARA O ADMINISTRADOR
- Acesso ao dispositivo com login
- Criação de usuários dependentes (se necessário)
- Cadastro de medicamentos, horários e notificações para dependentes
- Acompanhamento em tempo real da ingestão de medicamentos
- Modificação e exclusão de medicamentos

### PARA O USUÁRIO
- Acesso ao aplicativo
- Acompanhamento de medicamentos e horários no calendário
- Recebimento de alertas sonoros e pop-ups nos horários dos medicamentos
- Registro da ingestão de medicamentos



## Características dos usuários
Usuarios de todas as idades, desde adultos ou adolecentes que querem ter um controle maior sobre os medicamentos dos filhos ou irmãos até idosos e pessoas dependentes de cuidados medicos.

*O UNICO CRITERIO DE USO SERIA O CONHECIMENTO MINIMO SOBRE CELULARES COMO SABER CLICAR EM UMA TELA
*

## Hipóteses de trabalho
Sistema operacional Windows ou Linux<br>
Ferramentas utilizadas: PlantUML, Google Drive, markdown<br>

# Requisitos específicos

## Interfaces externas
### Visão geral
Iterface intuitiva e direta para o usuario, tendo a principal
tela do aviso o mais simples e compacta possivel<br>

As entradas serão resumidas pelos dados de do usuario sobre a ingestão ou não do medicamento<br>

As saidas serão relatorio e planilhas contendo os horarios e dados informados pelo usuario;<br>


## Requisitos funcionais
### Diagramas de casos de uso
![](https://github.com/Luiz-Felipe-Trindade/MedicAe/blob/main/ABEX.png?raw=true)

```
@startuml
!theme blueprint
left to right direction


actor Administrador as U

note left of U : Responsável/ Cuidador/ AutoGerenciador
actor Usuário as B
note right of B : Dependente/ Medicado/ Paciente
rectangle "MedicAê App" {
   usecase (Criar Conta) as CC
   usecase (Aceitar Termos De Uso) as AT
   usecase (Efetuar Login) as EL

   U -- EL
   EL ..> CC : Extend
   EL ..> AT : Include 
 
  
  
    usecase (Gerenciar Próprio Tratamento) as GP
  
  GP -- (Cadastrar Notificações)
  
  
  usecase (Gerenciar Tratamento do Dependente) as GTD
  (Cadastrar Perfil do Dependente) .-> (Cadastrar Notificações) : include
  U -- GP
  U -- GTD
  GTD -- (Cadastrar Perfil do Dependente)
  
  U -- (Acompanhar Ingestão de Medicamentos)



  usecase (Receber Notificação) as RN
  RN .> (Cadastrar Notificações) : include 
  RN -- B
  (Responder Notificação) .> RN : include
  (Responder Notificação) -- B
  

  

}
@enduml
```
   

### Fluxos dos casos de uso
(a definir)
## Requisitos não-funcionais
### Requisitos de desempenho
(a definir)

### Requisitos de dados persistentes
(a definir)

### Restrições ao desenho
(a definir)
### Atributos de Qualidade
Indica os atributos de qualidade, seguindo as características e sub características
recomendadas pela norma [ISO-9126](https://drive.google.com/open?id=14-
OfxrvT5pD4sblFt234r8NPBNwt2HmG) ou mais atual.

## Objetos/Classes
### Modelo Conceitual
![image](https://github.com/Luiz-Felipe-Trindade/MedicAe/assets/135871914/e49477f8-f099-4687-9dd1-95d907c47c35)


```
@startuml
!theme blueprint
class Dependente {

}

class Usuário {
  - nome: String
  - email: String
  - senha: String
}
class Administrador {


}

class Sistema {
  - dependente: String 

}

class Tratamento {
  - horario: DataTime
  - medicamentos: String
  - notificações: String
}

class Notificacao {
  - mensagem: String
  - dataHora: DateTime
  - Resposta
}



Administrador --> Usuário
Administrador "1.." -- "..1" Sistema : interage
Administrador "1.." --> "1..*" Tratamento : gera
Dependente --> Usuário
Tratamento "1..*" --> "..1" Usuário : pertence
Sistema -- Tratamento
Tratamento "1.." -- "1..*" Notificacao : possui
Usuário "1.." -- "1..*" Notificacao : possui
@enduml
```

### DSS – Diagramas de Sequência do Sistema
(a definir)
### Contratos (das Operações do DSS)

### Classes de Implementação

(a definir)

# Análise de UCP
(a definir)

# Anexos

![Screenshot 2023-10-19 204909](https://github.com/Luiz-Felipe-Trindade/MedicAe/assets/135871914/fde3d248-ff50-4f71-8e34-e2b0b995b047)
<br>
![BPMN](https://github.com/Luiz-Felipe-Trindade/MedicAe/assets/135871914/139b2301-ee03-40cb-bd3f-c155b79f6da8)
![Trello png](https://github.com/Luiz-Felipe-Trindade/MedicAe/assets/135871914/54385fb3-eb11-4ec1-a32b-b425846451d2)

# Wireframes
![](https://github.com/Luiz-Felipe-Trindade/MedicAe/blob/main/1.png?raw=true)<br>
![](https://github.com/Luiz-Felipe-Trindade/MedicAe/blob/main/2.png?raw=true)<br>
![](https://github.com/Luiz-Felipe-Trindade/MedicAe/blob/main/3.png?raw=true)<br>
![](https://github.com/Luiz-Felipe-Trindade/MedicAe/blob/main/4.png?raw=true)<br>
![image](https://github.com/Luiz-Felipe-Trindade/MedicAe/assets/135871914/c4bf229c-7829-41b7-8c19-d4f1535d89f2)
<br>
![Captura de tela 2023-12-14 194223](https://github.com/Luiz-Felipe-Trindade/MedicAe/assets/135871914/ca77775b-cec0-498f-982b-d8dff4206e50)
![Captura de tela 2023-12-14 193614](https://github.com/Luiz-Felipe-Trindade/MedicAe/assets/135871914/e60b74d2-f198-4dff-8fde-ae0c7e84a9c7)
![Captura de tela 2023-12-14 193731](https://github.com/Luiz-Felipe-Trindade/MedicAe/assets/135871914/cc35d7a8-103e-4ffc-a4de-808423ace6e3)



# Referências

IEEE Std. 830 – 1993. IEEE Recommended Practice for Software Requirements Specifications.
IEEE ISO/IEC/IEEE 29148 – 2011. IEEE Systems and software engineering — Life cycle processes
— Requirements engineering.

