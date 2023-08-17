# Documentação da API wger.de
Bem-vindo à documentação da API wger.de! Esta documentação fornece informações detalhadas sobre como usar a API para acessar dados relacionados a exercícios físicos, treinamentos e nutrição. A API wger.de é uma valiosa fonte de informações para desenvolvedores que desejam integrar dados de fitness e saúde em seus aplicativos.

## Visão Geral da API
A API wger.de é uma API RESTful que oferece acesso a uma variedade de recursos relacionados a exercícios físicos, treinamentos e nutrição. Ela é baseada no protocolo HTTP e utiliza URLs e métodos HTTP para interagir com os recursos.

### Base URL
A URL base para todas as solicitações à API é: https://wger.de/api/v2/

# Recursos Principais
A seguir estão os principais recursos disponíveis na API wger.de:

### Exercícios
`GET /exercise/`: Obtém uma lista de exercícios disponíveis. <br/>
`GET /exercise/{id}/`: Obtém detalhes de um exercício específico pelo seu ID.
### Treinos
`GET /workout/`: Obtém uma lista de treinos disponíveis. <br/>
`GET /workout/{id}/`: Obtém detalhes de um treino específico pelo seu ID.
# Autenticação
A API wger.de não requer autenticação para acessar os recursos públicos. No entanto, alguns recursos podem exigir autenticação ou uma chave de API para acessar informações específicas.

# EndPoints
Os endpoints são uma parte fundamental da arquitetura de uma API, permitindo que os desenvolvedores acessem e interajam com os recursos e serviços oferecidos por um sistema por meio de requisições HTTP ou outros protocolos de comunicação, dentre eles:

### UserProfile
` /userprofile/{userprofile}`: Obtém o perfil do usuário. <br/>

### WorkoutSession
` /workoutsession/{workoutsession}`: Usuário cria uma sessão de treino. <br/>

### WorkoutLog
` /workoutlog/{workoutlog}`: Usuário inicia uma sessão de treino. <br/>

### ScheduleStep
` /schedulestep/{schedulestep}`: Escalação do calendário de treino do usuário. <br/>

### Muscle
` /muscle/{muscle}`: Obtém o grupo muscular selecionado pelo usuário. <br/>

### Setting-RepetitionUnit
` /setting-repetitionunit/{setting-repetitionunit}`: Define o número de repetições para o exercicío selecionado pelo usuário. <br/>

### Video
` /video/{video}`: Exibe Video de exemplo do treino. <br/>

### Variation
` /variation/{variation}`: Exibe Variação do exercício. <br/>

### ExerciseCategory
` /exercisecategory/{exercisecategory}`: Define categoria do exercício. <br/>

### ExerciseBaseInfo
` /exercisebaseinfo/{exercisebaseinfo}`: Define as informações sobre o exercício. <br/>

### Equipment
` /equipment/{equipment}`: Exibe o(s) equipamento(s) apropriados para o exercício. <br/>

### Deletion-Log
` /deletion-log/{deletion-log}`: Deleta o exercício. 