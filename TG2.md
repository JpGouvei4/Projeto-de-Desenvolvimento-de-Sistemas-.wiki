Especificação do Caso de Uso

•Identificador: UC-01
•Nome: Monitoramento de Custo de Energia Residencial
•Atores: Usuário (Proprietário da residência), Sensor de Energia, Fornecedores de Energia
•Descrição: Este caso de uso descreve a funcionalidade do sistema de monitoramento de energia residencial, que permite aos proprietários de residências monitorar e controlar o consumo de energia em suas casas, com o objetivo de reduzir custos e impacto ambiental.
•Pré-condição: 
   - Os sensores de energia estão instalados e funcionando corretamente na residência.
   - O sistema está instalado e configurado no dispositivo do usuário.
•Pós-condição:
   - Os dados de consumo de energia são registrados e disponíveis no sistema.
   - O usuário pode visualizar seu consumo de energia em tempo real.
   - O usuário pode definir metas de economia de energia.
   - Os fornecedores de energia têm acesso aos dados agregados para otimizar seus serviços.

•Fluxo Principal:

1. Usuário: abre o aplicativo móvel.
2. Sistema: se conecta aos sensores de energia na residência, que coletam dados de consumo de energia e os exibem em tempo real para o usuário.
3. Usuário: pode definir metas de economia de energia por meio do aplicativo.
4. Sistema: os dados de consumo são registrados para análise futura.

•Fluxos Alternativos:
Definição de Metas de Economia de Energia:

1. Usuário: define metas de economia de energia.
2. Sistema: verifica se as metas foram atingidas.
2.1. Se as metas são atingidas, o usuário é notificado.
2.2. Caso contrário, o usuário recebe recomendações para economizar energia.

Acesso de dados dos Fornecedores de energia:

1.Fornecedor de energia: Realiza o cadastro no sistema como um fornecedor de energia.
2.Sistema: Confirma o cadastro.
3.Fornecedor de energia: Solicita os dados do consumo de energia dos usuários 
4.Sistema: Fornece os dados dos usuários para o fornecedor
5.Fornecedor de energia: Recebe os dados, os examina e realizam alternativas para otimizar serviços.

•Fluxos de Exceção:

Falha na Conexão com Sensores:

1.Sensores: se a conexão com os sensores falhar.
2.Sistema: será exibida uma mensagem de erro.
3.Usuário: pode tentar novamente ou verificar a conexão dos sensores.

Dados Incorretos:

1.Sensores: fornecerem dados incorretos
2.Sistema: notifica o usuário sobre a inconsistência.
3.Usuário: pode verificar os sensores ou entrar em contato com o suporte técnico.
