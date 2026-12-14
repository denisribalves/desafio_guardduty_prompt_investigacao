# Mitigações contra brute force e password spraying

## Prevenção
1. **Autenticação forte:** senhas longas, únicas e bloqueio de senhas comuns ou comprometidas.
2. **MFA:** preferir métodos resistentes a phishing quando disponíveis.
3. **Rate limiting:** limitar tentativas por conta, origem e janela de tempo.
4. **Atraso progressivo:** aumentar o intervalo após falhas, evitando bloqueios que facilitem negação de serviço.
5. **Política de bloqueio:** definir limites, duração e processo seguro de desbloqueio.
6. **Redução da superfície:** desabilitar serviços não utilizados e remover contas padrão.
7. **Segmentação:** restringir FTP/SMB às redes e hosts que realmente necessitam.
8. **Protocolos seguros:** evitar FTP sem criptografia; preferir SFTP/FTPS conforme arquitetura. Desabilitar SMBv1 e aplicar configurações modernas.

## Detecção
Monitorar:
- picos de falhas de autenticação;
- uma origem tentando autenticar em muitas contas;
- tentativas distribuídas contra uma conta;
- autenticações fora do padrão;
- falhas seguidas de sucesso;
- criação ou alteração inesperada de contas e privilégios.

Correlacionar logs do sistema operacional, serviço FTP/SMB, aplicação web, firewall e SIEM.

## Resposta
1. Validar o alerta e o escopo.
2. Preservar logs e horários.
3. Bloquear ou limitar a origem quando apropriado.
4. Proteger contas afetadas e redefinir credenciais por canal seguro, se necessário.
5. Revogar sessões e tokens potencialmente expostos.
6. Verificar acessos bem-sucedidos e atividades posteriores.
7. Corrigir a causa raiz e documentar lições aprendidas.

## Métricas
- tentativas falhas por conta e por origem;
- contas distintas atingidas por origem;
- falhas seguidas de sucesso;
- tempo entre alerta e triagem;
- percentual de contas protegidas por MFA;
- serviços legados expostos sem necessidade.
