# Editar a página para ver o json formatado bonitinho

## O JSON que uma pessoa vê ao ver acessar sua tela de edição de perfil
`
{
  "id": "190238019",
  "name": "Fulano de Tal",
  "email": "fulano.tal@gmail.com",
  "phone": "199983776547",
  "permission": "student"
}
`
## O json que vem para a tela chamada "turmas" deve receber uma coleção de turmas 

`
{
   "classes": [
    {
      "id": "021303",
      "name": "Ciclo 01",
      "typeOfClass": "\"Ciclo\"",
      "location": "Sala 7/8",
      "weekday": "segunda-feira",
      "startingWeek": "20",
      "endingWeek": "46",
      "startTime": "22:00",
      "endTime": "23:30",
      "collaborators": [
        {
          "id": "123124",
          "name": "\"Fulano de Tal\"",
          "email": "fulano.tal@gmail.com",
          "phone": "19999091120"
        },
        {
          "id": "897987",
          "name": "Sicrano",
          "email": "sicrano.silva@hotmail.com",
          "phone": "null"
        }
      ]
    },
    {
      "id": "021303",
      "name": "Ciclo 01",
      "typeOfClass": "\"Turma Livre\"",
      "location": "Sala SSP",
      "weekday": "sabado",
      "startingWeek": "20",
      "endingWeek": "46",
      "startTime": "22:00",
      "endTime": "23:30",
      "collaborators": [
        {
          "id": "123124",
          "name": "\"Fulano de Tal\"",
          "email": "fulano.tal@gmail.com",
          "phone": "19999091120"
        },
        {
          "id": "897987",
          "name": "Sicrano",
          "email": "sicrano.silva@hotmail.com",
          "phone": "null"
        }
      ]
    },
    {
      "id": "021303",
      "name": "Ciclo 01",
      "typeOfClass": "\"Turma Livre\"",
      "location": "Sala SSP",
      "weekday": "sexta",
      "startingWeek": "02",
      "endingWeek": "28",
      "startTime": "15:30",
      "endTime": "17:00",
      "collaborators": [
        {
          "id": "123124",
          "name": "\"Fulano de Tal\"",
          "email": "fulano.tal@gmail.com",
          "phone": "19999091120"
        },
        {
          "id": "897987",
          "name": "Sicrano",
          "email": "sicrano.silva@hotmail.com",
          "phone": "null"
        }
      ]
    }
  ]
}
`
## O JSON que mostra os detalhes de uma turma deve vir como um objeto descritivo de turma:
`
{
      "id": "021303",
      "name": "Ciclo 01",
      "typeOfClass": "\"Ciclo\"",
      "location": "Sala 7/8",
      "weekday": "segunda-feira",
      "startingWeek": "20",
      "endingWeek": "46",
      "startTime": "22:00",
      "endTime": "23:30",
      "collaborators": [
        {
          "id": "123124",
          "name": "\"Fulano de Tal\"",
          "email": "fulano.tal@gmail.com",
          "phone": "19999091120"
        },
        {
          "id": "897987",
          "name": "Sicrano",
          "email": "sicrano.silva@hotmail.com",
          "phone": "null"
        }
      ]
    }
`

## Na tela de minhas presenças em uma turma em específico, devo receber uma coleção de objetos presença
`
{
  "attendance": [
    {
      "id": "123125",
      "classId": "123897",
      "weekNumber": "02",
      "weekday": "segunda",
      "fullpresence": true,
      "replacementClass": true
    },
    {
      "id": "123125",
      "classId": "123897",
      "weekNumber": "03",
      "weekday": "terça",
      "fullpresence": true,
      "replacementClass": false
    },
    {
      "id": "123125",
      "classId": "123897",
      "weekNumber": "04",
      "weekday": "terça",
      "fullpresence": true,
      "replacementClass": false
    },
    {
      "id": "123125",
      "classId": "123897",
      "weekNumber": "05",
      "weekday": "quarta",
      "fullpresence": true,
      "replacementClass": true
    }
  ]
}`

## Na vista de um administrador, ao clicar para ver todos os administradores, ele deve ver

`
{
  "administrators": [
    {
      "id": "1231251",
      "name": "Fulano Admin",
      "email": "fulano.admin@gmail.com",
      "phone": "19998765644",
      "permissions": "admin"
    },
    {
      "id": "1231251",
      "name": "Fulano Admin",
      "email": "fulano.admin@gmail.com",
      "phone": "19998765644",
      "permissions": "admin"
    },
    {
      "id": "1231251",
      "name": "Fulano Admin",
      "email": "fulano.admin@gmail.com",
      "phone": "19998765644",
      "permissions": "admin"
    },
    {
      "id": "1231251",
      "name": "Fulano Admin",
      "email": "fulano.admin@gmail.com",
      "phone": "19998765644",
      "permissions": "admin"
    },
    {
      "id": "1231251",
      "name": "Fulano Admin",
      "email": "fulano.admin@gmail.com",
      "phone": "19998765644",
      "permissions": "admin"
    }
  ]
}`

## Mesmo exemplo acima mas agora vendo todos os colaboradores
`
{
  "collaborators": [
    {
      "id": "1231251",
      "name": "Fulano collaborator",
      "email": "fulano.collaborator@gmail.com",
      "phone": "19998765644",
      "permissions": "collaborator"
    },
    {
      "id": "1231251",
      "name": "Fulano collaborator",
      "email": "fulano.collaborator@gmail.com",
      "phone": "19998765644",
      "permissions": "collaborator"
    },
    {
      "id": "1231251",
      "name": "Fulano collaborator",
      "email": "fulano.collaborator@gmail.com",
      "phone": "19998765644",
      "permissions": "collaborator"
    },
    {
      "id": "1231251",
      "name": "Fulano collaborator",
      "email": "fulano.collaborator@gmail.com",
      "phone": "19998765644",
      "permissions": "collaborator"
    },
    {
      "id": "1231251",
      "name": "Fulano collaborator",
      "email": "fulano.collaborator@gmail.com",
      "phone": "19998765644",
      "permissions": "collaborator"
    }
  ]
}`

## Mesma coisa dos dois acima mas para alunos

`
{
  "students": [
    {
      "id": "9871312AB",
      "name": "Beltrano Coelho",
      "email": "null",
      "phone": "null",
      "permission": "student"
    },
    {
      "id": "9871312AB",
      "name": "Beltrano Coelho",
      "email": "coelho.beltrano@ig.com.br",
      "phone": "19837584733",
      "permission": "student"
    },
    {
      "id": "9871312AB",
      "name": "Beltrano Coelho",
      "email": "coelho.beltrano@ig.com.br",
      "phone": "198375222733",
      "permission": "student"
    },
    {
      "id": "9871312AB",
      "name": "Beltrano Coelho",
      "email": "coelho.beltrano@ig.com.br",
      "phone": "19837584733",
      "permission": "student"
    }
  ]
}`