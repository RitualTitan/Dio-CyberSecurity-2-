🛡️ Estudo Prático: Entendendo Ransomware e Keyloggers (e como se defender)

Projeto desenvolvido como parte do desafio de Cibersegurança, com foco em compreender o funcionamento de ameaças digitais e, principalmente, em documentar estratégias de defesa e prevenção.

⚠️ Aviso ético e de escopo

Este repositório tem finalidade exclusivamente educacional e defensiva. Ele não contém malware funcional — nem keylogger, nem ransomware operacional. O objetivo aqui é entender como essas ameaças agem para saber se proteger delas, não construí-las. A única parte prática incluída é uma demonstração segura de criptografia simétrica, que opera sobre um arquivo de teste criado pelo próprio script.

📌 Sobre o projeto

A melhor forma de se defender de um ataque é entender a lógica por trás dele. Neste estudo eu descrevo, em nível conceitual, como funcionam duas das ameaças mais comuns no dia a dia — ransomware e keylogger — e reúno as medidas de defesa que realmente fazem diferença no mundo real.

A ideia não é "aprender a atacar", e sim enxergar o ataque pelos olhos de quem defende: onde ele entra, o que ele explora e como cada camada de proteção quebra a cadeia.

🔒 Como funciona um Ransomware (visão conceitual)

O ransomware é um tipo de ataque que sequestra os dados da vítima. Na prática, ele criptografa os arquivos usando uma chave que só o atacante possui e, em seguida, exibe uma mensagem de resgate exigindo pagamento (quase sempre em criptomoeda) para devolver o acesso.

O ponto crítico é o seguinte: a criptografia em si é uma tecnologia legítima e útil — é a mesma que protege suas conversas e seus pagamentos. O que torna o ransomware uma ameaça é o contexto malicioso: cifrar os dados de alguém sem consentimento e reter a chave como refém.

A porta de entrada costuma ser humana ou técnica: um e-mail de phishing com anexo malicioso, um programa pirata baixado de fonte duvidosa, ou a exploração de uma vulnerabilidade em um sistema desatualizado. Por isso a defesa começa muito antes da criptografia acontecer.

⌨️ Como funciona um Keylogger (visão conceitual)

O keylogger é um tipo de spyware (software espião) cujo objetivo é registrar tudo o que a vítima digita — senhas, números de cartão, mensagens — para depois roubar essas informações.

Ele raramente chega sozinho: normalmente vem disfarçado dentro de um programa aparentemente inofensivo (um "crack", um instalador falso, um anexo). Depois de instalado, tenta passar despercebido e, em muitos casos, envia os dados capturados para o atacante pela internet.

O aprendizado defensivo mais importante aqui é: uma senha roubada por um keylogger perde quase todo o valor se a conta tiver segundo fator de autenticação (2FA/MFA). Mesmo com a senha em mãos, o atacante esbarra em um código que ele não tem. Essa é uma das razões pelas quais o 2FA é tão insistentemente recomendado.

🧪 Demonstração prática segura: Criptografia Simétrica (Fernet)

Para demonstrar, de forma segura e ética, a mecânica que está por trás do ransomware (a criptografia), o script demo_cripto.py faz o seguinte:

Cria um arquivo de teste (arquivo_teste.txt) com um conteúdo de exemplo;
Gera uma chave com a biblioteca cryptography (Fernet);
Cifra o conteúdo e salva em arquivo_teste.txt.enc;
Decifra de volta, provando que, com a chave correta, o dado é recuperado.

Repare na diferença fundamental para um ataque real: aqui não há mensagem de resgate, não há varredura de pastas do sistema e a chave fica com você. É um estudo de criptografia, não uma ferramenta de sequestro.

▶️ Como executar
bash
pip install cryptography
python demo_cripto.py
🛡️ Reflexão sobre Defesa e Prevenção

Esta é a parte central do estudo. Nenhuma defesa isolada resolve tudo — a segurança real vem de camadas que, juntas, quebram a cadeia do ataque em pontos diferentes.

Backup é a defesa número 1 contra ransomware. Se você tem uma cópia offline ou imutável dos seus dados, o sequestro perde o poder: basta restaurar. O ideal é seguir a regra 3-2-1 (três cópias, em dois tipos de mídia, uma delas fora do local). Um backup conectado à mesma máquina, porém, também é criptografado no ataque — por isso ele precisa estar isolado.

Atualização e correção de vulnerabilidades (patching). Boa parte das invasões explora falhas já conhecidas e já corrigidas em sistemas que simplesmente não foram atualizados. Manter o sistema operacional e os programas em dia fecha a porta antes que ela seja usada.

Princípio do menor privilégio. Cada usuário e cada processo deve ter apenas as permissões necessárias para sua função. Assim, se uma conta for comprometida, o estrago fica contido — o atacante não herda poderes de administrador automaticamente. No Linux, isso aparece de forma muito concreta no cuidado com sudo, permissões de arquivos e contas de serviço.

Antivírus e EDR. O antivírus tradicional detecta ameaças conhecidas; soluções de EDR (Endpoint Detection and Response) vão além, observando comportamentos suspeitos — como um processo que começa a cifrar muitos arquivos de uma vez — e permitindo resposta rápida.

Firewall e segmentação de rede. O firewall controla o que entra e sai da rede, ajudando a bloquear a comunicação de um malware com o atacante. A segmentação impede que uma máquina infectada contamine livremente todas as outras.

Sandboxing. Executar um arquivo desconhecido dentro de um ambiente isolado (sandbox) permite observar o que ele faz sem risco para o sistema real. É uma técnica muito usada para analisar suspeitos antes de confiar neles.

MFA / Autenticação de dois fatores. Como já citado, o segundo fator torna uma senha roubada quase inútil. É talvez a medida de maior retorno pelo esforço que exige.

Conscientização do usuário. A maioria dos ataques começa com um clique humano — um anexo, um link, um download. Um usuário que desconfia de e-mails estranhos e evita programas piratas vale mais que qualquer ferramenta, porque impede o ataque na origem.

🧰 Tecnologias e referências
Python 3 — Documentação oficial
Cryptography (Fernet) — cryptography.io
📚 Créditos

Projeto desenvolvido como parte do desafio de Cibersegurança, com abordagem defensiva e educacional.
