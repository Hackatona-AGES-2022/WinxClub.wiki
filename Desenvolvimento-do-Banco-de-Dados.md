Para desenvolver o banco de dados primeiramente pensamos nas entidades que iriamos precisar e escolhemos as seguintes: imigrantes, pais de origem, endereço e área profissional, porém como todas essas entidades menos a dos imigrantes acabaram tendo apenas um id e uma string, escolhemos fazer um banco de dados com apenas uma entidade, a imigrantes, na imagem abaixo vemos o que essa tabela guarada:

![image](https://user-images.githubusercontent.com/45777166/170834807-674e38e3-39bf-43e3-8ea1-02cefeef420e.png)


Para implementar o banco de dados usamos **PostgreSQL**, usamos o framework **JPA**.

O Banco de dados se trata de apenas uma tabela, contendo o cadastro dos imigrantes.
Para cadastrar um imigrante usamos a rota /cadastro. A imagem do imigrante não é salva no Banco de Dados.

Rotas:
/cadastros  - Cadastro de imigrante
/cadastros/file?id= - Upa imagem com parâmetros
/cadastros/file/{id} - get da imagem
/upBar/pesquisa?pesquisa - retorna uma lista de imigrantes com o parâmetro pesquisado
/upBar/sair - desconecta da conta
/home/login?email - loga com a conta do e-mail passado por parâmetro
/home/exDestaque - retorna uma lista com os imigrantes em destaque do site
/home/exPerfil - retorna uma referência para o perfil logado atualmente


 

