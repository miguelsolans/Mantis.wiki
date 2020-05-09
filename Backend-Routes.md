## User
* [/user](http://localhost:3030/user): Interface REST de Utilizadores
##### GET / 

##### POST /login
Autenticação no Servidor de Dados. Retorna token para acesso a informação sensível
<table>
<tr>
<td align="top"><b>username</b><br><i>required</i></td>
<td>Username registado na plataforma<br><br><i>Exemplo: miguelsolans</i></td>
</tr>
<tr>
<td align="top"><b>password</b><br><i>required</i></td>
<td>Password do usuário<br><br><i>Exemplo: IAmForgetful</i></td>
</tr>
</table>

* **200**: Sucesso
```
{
   "title": "Success!",
   "message": "User logged on successfully",
   "token": "TOKEN.FOR.AUTHENTICATION",
   "user": {
      "username": "miguelsolans",
      "fullName": "Carlos Miguel Rebelo Solans" 
   }
}
```
* **401**: Erro, username ou password inválidos 
```
{
   "title": "Error",
   "message": "Error message",
}
```

## Processos
* [/processo](http://localhost:3030/processo): Interface REST de Processos

##### 🔒 GET / 
Lista de processos registados na base de dados

```
{
   _id: "13253",
   processo: "13253",
   initiatedBy: "miguelsolans
   idAluno: "PG41841",
   nomeAluno: "Carlos Miguel Rebelo Solans",
   instProv: "Instituto Politécnico do Cávado e do Ave",
   cursoProv: "Licenciatura em Engenharia de Sistemas Informáticos",
   data: 2020-04-24T22:34:00.794Z
}
```
<table>
<tr>
<td valign="top"><b>year</b><br><i>optional</i></td>
<td>Dado um número ano lista todos os processos registados nesse mesmo ano<br><br><i>Exemplo: 2018</i></td>
</tr>
</table>

##### 🔒 GET /:id/processes
Lista de equivalências de um aluno 

##### 🔒 POST /
Registar um aluno na plataforma

<table>
<tr>
	<td align="top"><b>processo</b><br><i>required</i></td>
	<td>Identificador do Processo<br><br><i>Exemplo: INT-SAUM_2020_13253</i></td>
</tr>

<tr>
	<td align="top"><b>idAluno</b><br><i>required</i></td>
	<td>Identificador do Aluno<br><br><i>Exemplo: PG41841</i></td>
</tr>

<tr>
	<td align="top"><b>nomeAluno</b><br><i>required</i></td>
	<td>Nome do aluno<br><br><i>Exemplo: Carlos Miguel Rebelo Solans</i></td>
</tr>

<tr>
	<td align="top"><b>instProv</b><br><i>required</i></td>
	<td>Instituição Proveniente<br><br><i>Exemplo: Instituto Politécnico do Cávado e do Ave</i></td>
</tr>

<tr>
	<td align="top"><b>cursoProv</b><br><i>required</i></td>
	<td>Curso Proveniente<br><br><i>Exemplo: Licenciatura em Engenharia de Sistemas Informáticos</i></td>
</tr>

</table>

##### 🔒 PUT /:id 
Adicionar uma equivalencia a um processo com identificador :id 

<table>
<tr>
	<td align="top"><b>semUcEquiv</b><br><i>required</i></td>
	<td>Semestre da UC equivalente<br><br><i>Exemplo: 1º semestre</i></td>
</tr>

<tr>
	<td align="top"><b>anoUcEquiv</b><br><i>required</i></td>
	<td>Ano letivo da UC equivalente<br><br><i>Exemplo: 2019/2020</i></td>
</tr>

<tr>
	<td align="top"><b>ucEquiv</b><br><i>required</i></td>
	<td>UC que será dada equivalencia<br><br><i>Exemplo: Desenvolvimento de Aplicações Web</i></td>
</tr>

<tr>
	<td align="top"><b>percent</b><br><i>required</i></td>
	<td>Percentil</i></td>
</tr>

<tr>
	<td align="top"><b>nota</b><br><i>required</i></td>
	<td>Nota de 0 a 20<br><br><i>Exemplo: 19</i></td>
</tr>

<tr>
	<td align="top"><b>ects</b><br><i>required</i></td>
	<td>Numero de ECTS<br><br><i>Exemplo: 6</i></td>
</tr>

<tr>
	<td align="top"><b>ucRealizada</b><br><i>required</i></td>
	<td>UC que foi realizada que dará a equivalencia<br><br><i>Exemplo: Multimédia e Desenvolvimento Web</i></td>
</tr>

</table>

##### 🔒 POST /:id/generate
Gerar PDF com a lista de equivalências de um aluno

##### 🔒 GET /:id/file/:filename
Obter ficheiro de equivalencias

<table>
<tr>
<td valign="top"><b>id</b><br><i>required</i></td>
<td>Identificador do processo<br><br><i>Exemplo: 13253</i></td>
</tr>
<tr>
<td valign="top"><b>filname</b><br><i>required</i></td>
<td>Nome do ficheiro PDF<br><br><i>Exemplo: 1588543303429</i></td>
</tr>
</table>

##### 🔒 DELETE /:id
Eliminar um processo da base de dados pelo seu identificador

## Universidades
* [/user](http://localhost:3030/universidade): Interface REST de Universidades
##### 🔒 GET /
Lista de universidades registadas no sistema

```
{
   "codInstit": 1234,
   "nomeInstit": "Instituto Politécnico do Cávado e do Ave",
   "cursos": [
      {
         "codCurso": 789,
         "grau": "Licenciatura",
         "nomeCurso": "Licenciatura em Engenharia de Sistemas Informáticos"
      }
   ]
}
```
<table>
<tr>
<td valign="top"><b>university</b><br><i>optional</i></td>
<td>Retorna os nomes dos cursos da universiade<br><br><i>Exemplo: Universidade do Minho</i></td>
</tr>
<tr>
<td valign="top"><b>course</b><br><i>optional (university required))</i></td>
<td>Retorna o nome das UC registadas de um Curso<br><br><i>Exemplo: Engenharia e Gestão Industrial (MI)</i></td>
</tr>
<tr>
<td valign="top"><b>course</b><br><i>optional (university required, course required))</i></td>
<td>Retorna Equivalencias dada a uma determinada UC<br><br><i>Exemplo: Laboratórios de Informática II</i></td>
</tr>
</table>