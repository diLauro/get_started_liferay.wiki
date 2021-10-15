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


## IntelliJ

1. Abra o IntelliJ

2. Clique em File/New/Project

3. Escolha a Opção "Liferay" à Esquerda e "Liferay Gradle Workspace" à direita e clique em "Next"

4. Preencha os dados do seu Projeto

5. Clique no menu "Gradle" localizado à Direita da Área de Trabalhao do IntelliJ

6. Clique em "Task/bundle/initBundle" e aguarde o processo finalizar

7. Clique em "Add Configuration" Localizado à Diretia do menu Navigation Bar

8. Clique no + à esquerda e escolha a opção Liferay Server

9. Coloque os Dados do seu projeto e aponte para a pasta Tomcat de Seu projeto na opção Liferay Server

10. Clique em Play para iniciar o Servidor Local

11. Após o carregamento completo do servidor, acesse no navegar o localhost (http://localhost:8080)

12. Defina o Nome do Portal, Idioma, Fuso Horário

13. Preencha seu Nome, sobrenome e e-mail e Clique em "Finalizar Configuração"

14. Dar aceite nos Termos de Uso

15. Crie um Senha

16. Defina o Lembrete de Senha

Seu projeto foi criado.