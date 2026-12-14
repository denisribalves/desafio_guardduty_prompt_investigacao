# Metodologia de auditoria

## Princípios
- Autorização explícita e escopo escrito.
- Ambiente virtual isolado.
- Um alvo por vez, baixa concorrência e poucas tentativas.
- Contas e strings sintéticas.
- Interromper o teste se houver instabilidade.
- Registrar evidências sem expor segredos.

## Inventário pré-teste

~~~bash
medusa -V
medusa -d
nmap --version
medusa -M ftp -q
medusa -M smbnt -q
medusa -M web-form -q
~~~

Os módulos e parâmetros disponíveis dependem da versão instalada.

## FTP
Confirme o serviço na VM Metasploitable 2 e execute o teste com conta fictícia e wordlist sintética. O exemplo está no README.

## Web / DVWA
Inspecione o formulário local para identificar método HTTP, caminho, nomes dos campos e resposta de falha. O módulo web-form recebe opções por parâmetros -m; consulte a ajuda da versão instalada.

Se o formulário exigir token CSRF ou estado de sessão dinâmico que o módulo não suporte, registre a limitação. Não remova controles de segurança nem teste sistemas externos. Uma demonstração manual, com poucas tentativas, é válida para documentar o conceito.

## SMB / password spraying
Password spraying significa testar uma única senha candidata contra várias contas, em vez de testar muitas senhas contra uma única conta. Neste exercício, use somente os nomes fictícios de wordlists/usuarios-lab.txt e a string demonstrativa de wordlists/senha-unica-demo.txt.

## Critérios de interpretação
- Uma tentativa registrada não prova autenticação.
- Confirme resultados no serviço-alvo e em seus logs.
- Diferencie falha, conta inexistente, bloqueio, timeout e erro de conectividade.
- Não registre nem publique senhas eventualmente aceitas.
- Se uma credencial de laboratório for aceita, registre apenas “autenticação de teste aceita” e não publique o segredo.

## Limitações
O comportamento e os parâmetros dos módulos Medusa variam por versão. A configuração do DVWA também varia. Registre as versões e não apresente comando não validado como resultado experimental.
