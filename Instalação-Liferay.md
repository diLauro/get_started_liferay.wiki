# Processo de Instalação

## Manual / Via Terminal

1. Criar ( no C: ) as Pastas Liferay e bundle:
* Na unidade C abrir o Git Bash
* `mkdir -p Liferay/bundle`

2. Baixar Liferay no site oficial na basta C:/Liferay/bundle (https://bit.ly/3aJeY8c):
* `Bundle with Tomcat (tar.gz)`

3. Utilize o Git Bash para descompactar o arquivo:
* Abra a pasta bundle: `cd Liferay/bundle/`
* `tar -xvzf {colocar-nome-do-tar.gz-baixado}`

4. Abra o PowerShell na pasta "liferay-ce-portal/tomcat-x.x.xx/bin", de acordo com seu projeto:
* `cd liferay-ce-portal/tomcat-x.x.xx/bin/`

5. Inicie o Servidor Local:
* `startup.bat run`

6. Após o carregamento completo do servidor, acesse no navegar o localhost (http://localhost:8080)

7. Defina o Nome do Portal, Idioma, Fuso Horário

8. Preencha seu Nome, sobrenome e e-mail e Clique em "Finalizar Configuração"

9. Dar aceite nos Termos de Uso

10. Crie um Senha

11. Defina o Lembrete de Senha

Seu projeto foi criado.





