O arquivo /etc/passwd é a lista de todos os usuários do sistema. Cada linha é um usuário e os campos são separados por dois-pontos (:). O terceiro campo é o UID (User ID). No Linux (especialmente Debian/Ubuntu), os usuários do sistema (serviços rodando em background) recebem UIDs menores que 1000. Usuários reais (humanos) recebem UIDs de 1000 para cima (com exceção do usuário nobody, que costuma ter um UID altíssimo como 65534).
Você vai olhar a tela e contar quantas linhas possuem o terceiro número sendo 1000, 1001, 1002, etc.

Para descobrir a distribuição e a versão exata do Linux que você está usando, execute o comando abaixo no seu terminal:bashcat /etc/os-release

Para ver apenas a versão (universal):bashhostnamectl
Use o código com cuidado.Para sistemas baseados em Debian/Ubuntu:bashlsb_release -a
Use o código com cuidado.Para sistemas baseados em RedHat/Fedora:bashcat /etc/redhat-release
Use o código com cuidado.
