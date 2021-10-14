# Processo de Instalação (Installation Process)

1. Instalar Java SE 8 (https://bit.ly/2X6fuu2);
  

2. Criar as seguintes Variáveis de Ambiente:
  * Variáveis de Usuário: JAVA_HOME (C:\Program Files\Java\jdk1.8.0_202\jre)
  * Variáveis do Sistema: Ao editar a variável Path adicione a seguinte variável: %JAVA_HOME%\bin

3. Desistale o Node.js caso tenha ele instalado;
  
4. Instale o NVM for Windows (https://bit.ly/3j3KRgy);
  
5. Através do NVM instale o Node 10.18.1:
 * `nvm install 10.18.1`
 * `nvm use 10.18.1`
 * `node -v` (confirme para confirmar a versão instalada)  

  
6. Instale globalmente os seguintes pacotes:
 * `npm install -g generator-liferay-bundle@2.8.0`
 * `npm install -g generator-liferay-fragments@1.7.0`
 * `npm install -g generator-liferay-js@2.26.0`
 * `npm install -g generator-liferay-theme@10.1.0`
 * `npm install -g yo@3.1.0`
 * `npm install -g yarn@1.22.15`
 * `npm install -g gulp@3.9.1`

7. Instale o JPM  

8. Instale o Blade CLI  

9. Instale o IntelliJ  
* Após instalar o IntelliJ instale o Plugin do Liferay

10. Instale PostgreSQL 
