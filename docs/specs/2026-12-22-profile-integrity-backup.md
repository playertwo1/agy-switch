# C6 — feat(profiles): criar backup atômico antes de alternar conta e validar JSON/permissões

> Rascunho de especificação. Esta PR altera apenas documentação. Implementação, build de aplicativo, validação em dispositivo e publicação não foram executados.

## Contexto / Oportunidade
Evitar corrupção de configuração ao trocar de perfil rapidamente (ex.: falta de espaço em disco ou encerramento abrupto), fazendo escrita atômica (.tmp → rename) e backup rotativo das últimas 3 trocas sem expor tokens.
## Critérios de Aceite
Testes cobrindo escrita atômica, JSON corrompido e rollback automático.

Entrega PC: incrementar versão, gerar EXE release versionado com changelog.

## Limites adicionais

Não copiar tokens, cookies, sessões ou arquivos de credenciais. Não alterar OAuth, contornar autenticação ou automatizar rodízio por cota. Testar apenas com perfis sintéticos.

## Validação da implementação futura

Validar esquema e acesso; falha de validação não muda o perfil ativo. Fazer backup atômico de metadados não secretos antes da troca, manter os últimos três válidos e restaurar o estado anterior em falha sem imprimir dados sensíveis.

Registrar comandos, versões e PASS / FAIL / NOT RUN. Publicar artefato versionado e changelog somente quando o escopo funcional e os testes aplicáveis estiverem concluídos, pelo processo de release do projeto.
