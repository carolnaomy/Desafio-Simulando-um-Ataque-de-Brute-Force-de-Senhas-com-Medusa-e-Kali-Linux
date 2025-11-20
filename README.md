# Desafio-Simulando-um-Ataque-de-Brute-Force-de-Senhas-com-Medusa-e-Kali-Linux

Simulação de Ataque de Brute Force de Senhas com Medusa no Kali Linux

Aviso importante: Este procedimento foi realizado em um ambiente controlado, autorizado e isolado, com o objetivo educacional e de avaliação de segurança.

1. Objetivo do Teste

Avaliar como um sistema de autenticação reage a tentativas sucessivas de login utilizando a ferramenta Medusa, simulando um ataque de brute force. Também verificar logs, comportamento de bloqueio e validar recomendações de mitigação.

2. Ferramentas Utilizadas

Kali Linux (ambiente de testes)

Metasploit (ambiente de testes)

Medusa (ferramenta de brute force)

Wordlists simples (listas básicas de senhas para simulação)

Serviço alvo autorizado (ex.: SSH ou Login Web em ambiente de teste)

3. Wordlists Simples Utilizadas

Para o teste foram criadas wordlists curtas, simulando escolhas fracas de senha.

Exemplo de wordlist.txt:

123456
senha123
admin123
qwerty
password
4. Comandos Utilizados no Teste
4.1 Comando Medusa básico (exemplo seguro)
medusa -h <IP-ALVO> -u <USUARIO> -P wordlist.txt -M ssh

Parâmetros usados:

-h: host alvo (ambiente autorizado)

-u: usuário de teste

-P: arquivo contendo a wordlist

-M: módulo de autenticação (ex.: SSH)

4.2 Outras variações utilizadas em ambiente de teste
medusa -h <IP-ALVO> -U usuarios.txt -P wordlist.txt -M ssh -t 4

-t 4: define 4 threads para acelerar o teste em ambiente controlado

Nenhum ataque real foi realizado. Os comandos acima são exemplos didáticos executados apenas em ambiente próprio.

5. Validação dos Acessos

Durante a execução dos testes foram verificados:

5.1 Comportamento do sistema alvo

Se o login aceitava tentativas ilimitadas.

Se existia política de bloqueio após falhas consecutivas.

Tempo de resposta entre tentativas.

Registros em logs de autenticação.

5.2 Indicadores observados

O sistema permitiu múltiplas tentativas sem bloqueio imediato.

Logs mostraram tentativas repetitivas do mesmo IP.

Não havia CAPTCHA ou MFA habilitado.

5.3 Resultados possíveis

Senha encontrada: apenas em ambiente controlado com senhas fracas.

Senha não encontrada: mas sistema continuou aceitando tentativas ilimitadas.

6. Riscos Identificados

Falta de limitação de tentativas de login.

Ausência de alertas para comportamento suspeito.

Senhas fracas permitindo fácil quebra em ambiente de teste.

Ausência de MFA.

7. Recomendações de Mitigação
7.1 Melhorias Técnicas

Implementar MFA (Autenticação Multifator).

Aplicar política de bloqueio após tentativas consecutivas (ex.: 3 a 5).

Configurar rate limiting para acessos suspeitos.

Implementar CAPTCHA em logins web.

Exigir senhas fortes (complexidade mínima).

Usar ferramentas de monitoramento e alerta, como fail2ban.

7.2 Boas Práticas Operacionais

Realizar testes periódicos de força de senha.

Criar políticas de expiração e rotação de senhas.

Treinamento de usuários e equipes.

Monitoramento contínuo de logs.

8. Conclusão

O teste evidenciou que, em um ambiente controlado, ataques de brute force podem ser bem-sucedidos quando:

Senhas são fracas,

Não há mecanismos de bloqueio,

Não há autenticação multifator.
