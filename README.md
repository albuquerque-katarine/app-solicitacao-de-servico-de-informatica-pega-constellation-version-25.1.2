# App Solicitação de Serviço de Informática
## Pega Constellation 
- Infinity Version 25.1.2

## Objetivo

Permite que um usuário selecione um **serviço de TI** disponível e receba uma **análise** e **solução** de um técnico.

## Definição da aplicação
Sistema desenvolvido em **Pega Platform** para gerenciamento de solicitações de serviços de informática. A aplicação permite que usuários selecionem serviços disponíveis, registrem problemas e recebam análise técnica com solução registrada pelo suporte de TI.

## Case Type - Solicitar Serviço

![alt text](image.png)

## Status

1.	Solicitação (Pendente-Solicitação)
2.	Análise (Aberto-Análise)
3.	Avaliação (Resolvido-SoluçãoInformada)
4.	Encerramento (Resolvido-Concluído)

## Stage: Solicitação

1.	Selecionar Serviço
    <br/>a.	Lista de Serviços (Data Reference)
    <br/>b.	Descrição do problema
    <br/>c.	Prioridade (Baixa | Média | Alta) 
    ![alt text](image-8.png)
2.	Confirmar Solicitação
    <br/>a.	Revisão das informações antes de enviar.
    ![alt text](image-9.png)

## Stage: Análise

1.	Analisar Solicitação
    <br/>a.	Técnico que verifica o serviço e avalia a descrição do problema.
    ![alt text](image-10.png)
2.	Definir Solução
    <br/>a.	Descrição da solução
    <br/>b.	Tipo de atendimento (Remoto | Presencial | Orientação ao usuário)
    ![alt text](image-11.png)

## Stage: Avaliação

1.	Enviar Avaliação Técnica
    <br/>a.	Descrição da solução
    <br/>b.	Observações
    ![alt text](image-12.png)
2.	Visualizar Solução
    <br/>a.	Usuário visualiza a resposta do técnico.
    ![alt text](image-13.png)

## Stage: Encerramento

1.	Confirmar Encerramento
    <br/>a.	Usuário confirma se o problema foi resolvido.

Há uma Decision para verificar o encerramento. 

Se não resolver o problema retorna para Análise, senão finaliza o caso.

![alt text](image-14.png)

## Flows

### Solicitação

![alt text](image-1.png)

### Análise

![alt text](image-2.png)

### Avaliação

![alt text](image-3.png)

### Encerramento

![alt text](image-4.png)

## Data Types

### ServiçoTI
- IDServico
- NomeServico
- Categoria
- Descrição
- TempoEstimado
### Tecnico
- IDTecnico
- Nome
- Especialidade
- Email
### Solicitante
- IDSolicitante
- Nome
- Email
- Telefone

## Propriedades principais do Case
- .ServicoSelecionado (Data Reference → ServiçoTI)
- .DescricaoProblema
- .Prioridade
- .TecnicoResponsavel
- .Solucao
- .TipoAtendimento

## Data Page Savable | D_SolicitanteSavable

![alt text](image-5.png)

## When | Data Page Savable

![alt text](image-6.png)

## Data Transform | Data Page Savable

![alt text](image-7.png)

## Detalhes (Imagem)

![alt text](image-15.png)

## Guia Serviços (Imagem | Tipo Query)

![alt text](image-16.png)

## Contatos

- E-mail: [kba.2879@gmail.com](mailTo:kba.2879@gmail.com)

- Linkedin: [/katarine-albuquerque](https://www.linkedin.com/in/katarine-albuquerque/)