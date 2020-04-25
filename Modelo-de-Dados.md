## Modelo de Dados
Os dados são armazenandos em Sistema de Base de Dados NoSQL, pelo que são armazenados em formato de JSON com diferentes Collections.
Nesta página, é dado a conhecer todas as Collections que compõem o sistema, informação sobre os dados e tipo de informação armazenada.

#### Users
```
{
   _id: "OBJECT ID, atribuído pelo MongoDB",
   email: "STRING, com EMAIL DO UTILIZADOR",
   fullName: "STRING, com NOME DO UTILIZADOR,
   password: "STRING, encriptada com BCRYPTJS",
   role: "STRING, com PAPEL DESEMPENHADO PELO UTILIZADOR"
}
```
#### Equivalências
A collection de equivalências é composta por duas partes. Em primeiro lugar, um objeto com informações gerais relativamente ao processo. Dentro deste mesmo objeto, a propriedade `equivalencias` é um *Array* com vários objetos que definem as unidades curriculares equivalentes do processo. Assim sendo: 
```
{
   _id: "OBJECT ID, atribuído pelo MongoDB",
   processo: "STRING, ID atribuído ao Processo",
   initiatedBy: "STRING, Username de quem iniciou o projecto",
   idAluno: "STRING, identificador do Aluno",
   nomeAluno: "STRING, Nome completo do Aluno",
   instProv: "STRING, Instituição que o Aluno é proveniente",
   cursoProv: "STRING, Curso proveniente do Aluno",
   data: "DATA de criação do processo",
   equivalencias: "ARRAY de objetos de EQUIVALENCIA"
}
```

A propriedade Equivalencias, é um *Array* de objetos que seguem a seguinte estrutura: 
```
{
   ucRealizada: "STRING, nome da UC já realizada",
   ects: "NUMBER, número de créditos da UC realizada",
   nota: "NUMBER, de 0~20, com a nota da UC realizada",
   anoLetivo: "STRING, formato YYYY/YYYY, ano letivo da UC realizada",
   percent: "NUMBER, ???? ",
   ucEquiv: "STRING, nome da UC que será dada equivalência",
   semUcEquiv: "STRING, formato Nº Semestre, da UC equivalente",
   createdBy: "STRING, nome de utilizador de quem concedeu a equivalência",
   createdAt: "DATE, quando foi inserida a equivalência"
}
```
#### Universidades
```
{
   codInstit: "NUMBER, código atribuido pela DGES à instituição ensino",
   nomeInstit: "STRING, nome da instituição de ensino"
}
```
