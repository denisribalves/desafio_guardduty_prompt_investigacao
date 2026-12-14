# Montagem do ambiente

## Topologia
Use três VMs: Kali Linux (auditoria), Metasploitable 2 (serviços de rede) e DVWA (aplicação web). Todas devem estar na mesma rede virtual isolada.

## VirtualBox
1. Desligue as VMs.
2. Em Configurações > Rede, selecione Host-only Adapter ou Internal Network.
3. Conecte as VMs à mesma rede isolada.
4. Não configure modo Bridge. Evite adaptador NAT simultâneo durante a prática.
5. Crie snapshots para retornar ao estado inicial.
6. Desligue as VMs ao terminar.

## Identificação
Em cada VM, consulte a configuração de rede local. No Kali:

~~~bash
ip -br address
ip route
~~~

Anote os IPs privados reais. Os IPs de exemplo do README não são garantidos.

## Descoberta limitada
Execute a partir do Kali e somente na sub-rede criada para o laboratório:

~~~bash
nmap -sn 192.168.56.0/24
~~~

Verifique apenas as portas necessárias no alvo que você controla:

~~~bash
nmap -sV -p 21,80,139,445 192.168.56.102
~~~

Ajuste o endereço para o alvo correto. Não amplie o escopo para redes externas.

## Regras
- Use contas fictícias descartáveis.
- Não reutilize senhas pessoais, acadêmicas ou corporativas.
- Não compartilhe clipboard ou pastas entre VMs sem necessidade.
- Não publique arquivos com cookies, tokens ou credenciais.
