# GLPI Service Desk Lab

Laboratório de estudos que simula a rotina de um service desk com o GLPI: estrutura de uma empresa fictícia, inventário, SLA por prioridade e chamados atendidos com diagnóstico e solução documentados.

> Ambiente de estudos, com usuários e equipamentos fictícios. Não contém dados reais de empresa ou de clientes.

## O que foi configurado

- **Departamentos:** Financeiro, RH, Comercial, Operações e TI
- **Grupos de atendimento:** Suporte N1, Suporte N2 e Infraestrutura
- **Categorias de chamados:** Acesso e senhas, Rede e internet, E-mail, Impressoras, Sistemas, Hardware e Solicitação de acesso
- **Usuários de teste:** 4 usuários finais (um por departamento) e 2 técnicos (N1 e N2)
- **Inventário:** 6 computadores, 2 impressoras e 2 monitores, vinculados a usuário e departamento, com status de uso
- **SLA de resolução por prioridade:** crítica 4h, alta 8h, média 1 dia, baixa 2 dias

## Chamados simulados

Cada chamado segue o fluxo: abertura com categoria, urgência e impacto → acompanhamento com o diagnóstico → solução registrada e encerramento.

Exemplos já trabalhados:

1. **Conta bloqueada após tentativas com senha expirada** — desbloqueio, reset de senha com troca obrigatória e validação com a usuária
2. **VPN não conecta em home office** — diagnóstico de senha expirada impedindo a autenticação
3. **Outlook não sincroniza e-mails novos** — perfil local corrompido, com webmail funcionando
4. **Impressora do setor offline** — endereço IP alterado após reinicialização, fila apontando para o endereço antigo
5. **Solicitação de acesso a pasta de outro departamento** — liberação somente leitura após aprovação do gestor responsável

Também estão roteirizados chamados de entrada de novo colaborador, caixa de e-mail cheia, computador lento, software não autorizado (negativa com alternativa homologada), sistema interno fora do ar com escalonamento N1 → N2, monitor sem imagem e arquivo apagado da pasta de rede.

## Base de conhecimento

Artigos curtos para o usuário final: troca de senha com segurança, impressora offline, como liberar espaço na caixa de e-mail e como abrir um chamado com as informações certas.

## Prints

_(adicionar em `prints/`: dashboard, lista de chamados, um chamado resolvido do diagnóstico ao encerramento, inventário e tela de SLA — sempre com usuários fictícios e sem senhas ou dados pessoais)_

## O que este laboratório pratica

- Triagem e categorização de chamados com urgência, impacto e SLA
- Registro de atendimento: diagnóstico, causa e solução, não só o fechamento
- Escalonamento entre N1 e N2 com as informações já coletadas
- Controle de acesso com aprovação e princípio do menor privilégio
- Inventário vinculado a usuário e departamento
