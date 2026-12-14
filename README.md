# DIO | Auditoria de autenticação com Kali Linux e Medusa

> Projeto educacional de ethical hacking em laboratório local, isolado e autorizado. Nunca use estas técnicas contra sistemas, redes, contas ou serviços de terceiros.

## Objetivo

Preparar um laboratório com Kali Linux, Metasploitable 2 e DVWA para compreender tentativas automatizadas de autenticação em FTP, formulários web e SMB, registrar evidências e propor mitigações.

## Escopo e segurança

- Alvos permitidos: somente VMs criadas e controladas pelo aluno.
- Rede: Host-only ou Internal Network no VirtualBox; sem modo Bridge.
- Carga: um alvo por vez, uma thread (-t 1) e listas pequenas.
- Contas: fictícias e descartáveis. Não reutilize senhas pessoais ou corporativas.
- Nenhuma senha real, token, chave privada, cookie ou credencial será versionada.
- Proibido testar IPs públicos, redes corporativas ou serviços de terceiros.

## Topologia

| VM | Função |
|---|---|
| Kali Linux | Estação de auditoria com Nmap e Medusa |
| Metasploitable 2 | Alvo didático para FTP e SMB |
| DVWA | Aplicação web intencionalmente vulnerável |

IPs de exemplo: Kali 192.168.56.10; Metasploitable 2 192.168.56.102; DVWA 192.168.56.103. Confirme os endereços reais nas VMs antes de testar; não presuma que esses IPs estejam configurados.

## Preparação

1. Instale as VMs no VirtualBox e configure todos os adaptadores como Host-only ou Internal Network.
2. Não use Bridge. Desative adaptadores NAT adicionais durante os testes.
3. Crie snapshots antes de alterar as VMs.
4. Identifique os endereços IP dentro de cada sistema.
5. No Kali, verifique as ferramentas:

~~~bash
ip -br address
nmap --version
medusa -V
medusa -d
~~~

## Cenário 1 — FTP / Metasploitable 2

Confirme que o IP pertence à VM vulnerável e que a porta está acessível:

~~~bash
nmap -sV -p 21 192.168.56.102
medusa -M ftp -q
~~~

Teste apenas a conta fictícia criada para o laboratório e a wordlist sintética deste repositório:

~~~bash
medusa -h 192.168.56.102 -u labuser -P wordlists/senhas-demo.txt -M ftp -t 1 -f
~~~

Substitua labuser somente pelo nome de uma conta descartável criada no alvo. A wordlist contém candidatas sintéticas de vários formatos (padrões de laboratório, variações alfanuméricas, símbolos e cadeias aleatórias). Não contém senhas reais nem listas de vazamentos.

## Cenário 2 — Formulário web / DVWA

Configure DVWA em nível Low somente dentro do laboratório. Confirme a versão, o IP local e os campos HTML reais. Consulte as opções do módulo:

~~~bash
medusa -M web-form -q
~~~

Modelo a adaptar após inspecionar o formulário local:

~~~bash
medusa -h 192.168.56.103 -u labuser -P wordlists/senhas-demo.txt -M web-form \
  -m 'FORM:/login.php' \
  -m 'FORM-DATA:POST?username=&password=&Login=Login' \
  -m 'DENY-SIGNAL:Login failed' -t 1 -f
~~~

Os campos, caminho e mensagem de falha precisam corresponder à instalação. Se houver token CSRF, cookie obrigatório ou estado de sessão que o módulo não acompanhe, registre a limitação e valide manualmente no navegador com conta descartável. Não tente contornar controles fora do escopo. Uma resposta HTTP isolada não prova autenticação.

## Cenário 3 — SMB / password spraying

Verifique somente os serviços da VM:

~~~bash
nmap -sV -p 139,445 192.168.56.102
medusa -M smbnt -q
~~~

Password spraying testa uma única senha candidata contra várias contas. Use somente os nomes fictícios e a string sintética deste repositório:

~~~bash
medusa -h 192.168.56.102 -U wordlists/usuarios-lab.txt \
  -P wordlists/senha-unica-demo.txt -M smbnt -t 1 -f
~~~

## Evidências e relatório

Preencha docs/relatorio.md somente após executar os testes. Registre versões, IPs privados efetivamente usados, serviço, quantidade de tentativas, resultado e limitações. Não publique credenciais encontradas. Sanitize capturas de tela removendo cookies, tokens, senhas, chaves, nomes pessoais e dados identificáveis.

## Wordlist de laboratório\n\n`wordlists/senhas-demo.txt` reúne candidatas sintéticas organizadas em formatos variados para exercitar a validação e a observabilidade no ambiente isolado. Os exemplos não representam um catálogo de senhas reais ou vazadas e não devem ser usados contra contas ou serviços reais.\n\n## Mitigações

- Senhas únicas, longas e bloqueio de senhas comuns/comprometidas.
- MFA resistente a phishing quando disponível.
- Rate limiting, atraso progressivo e bloqueio temporário proporcional.
- Monitoramento de falhas, alertas por volume e correlação por origem/conta.
- Desabilitar FTP simples; preferir SFTP/FTPS conforme necessidade.
- Restringir SMB por firewall e segmentação; desabilitar SMBv1.
- Menor privilégio, contas individuais e remoção de contas padrão.
- Detectar uma origem tentando poucas senhas contra várias contas.

## Estrutura

~~~text
.
├── README.md
├── .gitignore
├── docs/
│   ├── ambiente.md
│   ├── metodologia.md
│   ├── mitigacoes.md
│   └── relatorio.md
└── wordlists/
    ├── usuarios-lab.txt
    ├── senhas-demo.txt (candidatas sintéticas variadas)
    └── senha-unica-demo.txt
~~~

## Referências

- [Kali Linux](https://www.kali.org/)
- [DVWA](https://github.com/digininja/DVWA)
- [Medusa — documentação](https://jmk-foofus.github.io/medusa/medusa.html)
- [Medusa — manual](https://man.archlinux.org/man/medusa.1.en)
- [Nmap Reference Guide](https://nmap.org/book/)
- [VirtualBox User Manual](https://www.virtualbox.org/manual/)
- [Material DIO indicado no desafio (PDF)](https://hermes.dio.me/files/assets/2dd3d3ad-b7e5-4325-8d1d-ddd8e7205fea.pdf)

## Checklist de execução

- [ ] VMs instaladas e isoladas
- [ ] IPs privados confirmados
- [ ] FTP testado
- [ ] DVWA testado ou limitação documentada
- [ ] SMB testado
- [ ] Evidências sanitizadas adicionadas
- [ ] Relatório final revisado

**Status:** esta é a estrutura inicial do projeto. Marque as etapas somente depois de executá-las e registrar evidências reais.
