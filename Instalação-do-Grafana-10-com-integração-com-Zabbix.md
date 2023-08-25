Acesse o Grafana em seu navegador utilizando o endereço "http://grafana/.___._." ou http://IP_URL:3000, caso tenha alterado a porta. Use as credenciais padrão de nome de usuário "admin" e senha "admin" para fazer o login.

Imagem 

Após realizar o login pela primeira vez, você receberá uma solicitação para alterar a senha.

## INTEGRAÇÃO COM A BASE DE DADOS ZABBIX
Para integrar com a base de dados do Zabbix, siga estes passos:

Acesse o menu (1) "Administração" (2) "Plugins" (3) e localize o plugin do Zabbix. Em seguida, clique sobre ele.
IMAGEM

Digite "Zabbix" na barra de pesquisa (1) e depois clique sobre a opção encontrada (2).

IMAGEM
Clique em Enable (1)
IMAGEM
Retorne ao menu principal (1), acesse a seção "Connections" (2) e clique em "Data sources" (3).
IMAGEM
Clique em Add data sourece
IMAGEM
Digite "Zabbix" na barra de busca (1) e, em seguida, clique na opção correspondente (2).
IMAGEM
Agora, na seção de URL, digite "http://localhost/api_jsonrpc.php" ou insira os dados corretos da URL do seu servidor Zabbix.
IMAGEM
IMAGEM (do meu grafana)
Role a página um pouco mais e forneça o nome de usuário e senha do Zabbix (recomendo criar um usuário dedicado para essa integração).
IMAGEM
Clique em Save & test (1) Se tudo ocorrer bem você receberá uma mensagem de sucesso (2)
IMAGEM
Chegou a hora da parte emocionante: a criação dos seus próprios gráficos! Embora o foco principal deste tutorial tenha sido a instalação, vamos dar um passo adiante e criar um painel de controle para os serviços do Downdetector. Isso nos permitirá visualizar e acompanhar de maneira eficaz o status desses serviços. Vamos lá!

# CRIANDO UM PAINEL NO GRAFANA COM DADOS DO DOWNDETECTOR
## IMPORTAÇÃO DO DASHBOARD
Acesse o Grafana e siga o caminho > + > Import para importar o arquivo JSON, disponível para download através deste [Link](https://grafana.com/grafana/dashboards/13817-downdetector/).
IMAGEM IMPORTAÇÃO
Após a conclusão da importação, você verá um resultado semelhante a este:

