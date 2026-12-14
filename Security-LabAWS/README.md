# Security-LabAWS — Labs@AWS.dio.xyz

## Visão geral

Este diretório reúne a apresentação e o roteiro do laboratório didático de segurança **Labs@AWS.dio.xyz**. O ambiente foi planejado para estudo controlado com Kali Linux, Medusa, Metasploitable 2 e DVWA, executados em máquinas virtuais locais.

## Objetivos

- Preparar o VirtualBox e uma rede isolada (Host-only ou Internal Network).
- Instalar e atualizar o Kali Linux e instalar o Medusa.
- Preparar Metasploitable 2 e DVWA como alvos locais intencionalmente vulneráveis.
- Planejar exercícios controlados de autenticação FTP, formulário web DVWA e SMB/password spraying.
- Registrar evidências, analisar resultados e propor mitigações.

## Topologia de referência

```text
Host físico / VirtualBox
└── Rede isolada (Host-only ou Internal Network)
    ├── Kali Linux (estação de testes)
    └── Metasploitable 2 / DVWA (alvos de laboratório)
```

Os endereços IP devem ser descobertos e confirmados no ambiente local. Endereços vistos em exemplos ou rascunhos não são valores garantidos.

## Sequência de preparação

1. Instalar o VirtualBox e obter as imagens oficiais necessárias.
2. Criar a rede Host-only ou Internal Network. **Não utilizar Bridged.**
3. Criar a VM Kali Linux, instalar o sistema e atualizar os pacotes.
4. Instalar o Medusa e verificar sua disponibilidade.
5. Importar Metasploitable 2 e preparar DVWA na rede isolada.
6. Confirmar conectividade e registrar os IPs locais reais.
7. Executar somente os cenários autorizados, com listas sintéticas pequenas e concorrência limitada.
8. Guardar logs e evidências sem credenciais reais.
9. Aplicar mitigação, desligar as VMs e manter o isolamento.

## Conteúdo relacionado no repositório

- [Ambiente](../docs/ambiente.md)
- [Metodologia](../docs/metodologia.md)
- [Mitigações](../docs/mitigacoes.md)
- [Relatório](../docs/relatorio.md)
- [Wordlists de laboratório](../wordlists/)

## Wordlists

As listas em `wordlists/` são sintéticas e destinadas exclusivamente ao laboratório:
- `usuarios-lab.txt`
- `senhas-demo.txt` — conjunto de candidatas fictícias.
- `senha-unica-demo.txt` — senha fictícia única para demonstração de password spraying.

## Segurança e limites

- Execute os testes apenas em VMs próprias, isoladas e intencionalmente vulneráveis.
- Não use redes Bridged, sistemas corporativos, endereços públicos ou ativos de terceiros.
- Não utilize credenciais reais, vazadas ou pessoais.
- Não declare um teste como concluído sem execução e evidência verificável.
- Para DVWA, inspecione a versão instalada, os campos HTML, endpoint, tokens CSRF/sessão e a resposta real antes de adaptar qualquer comando.
- O AWS CloudTrail registra chamadas de API AWS; ele não substitui logs de autenticação SSH do sistema operacional.

## Status atual

**Documentação e estrutura de referência preparadas. Os testes práticos nas VMs ainda precisam ser executados e validados.** O relatório deve ser atualizado somente com resultados observados.

## Apresentação animada

O arquivo de apresentação previsto para este diretório é `Security-LabAWS.gif`. Ele deve ser adicionado aqui como arquivo binário para ser exibido diretamente no GitHub.
