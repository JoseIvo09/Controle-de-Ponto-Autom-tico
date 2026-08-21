# Controle de Ponto Automático

Aplicação web responsiva para registrar jornadas de trabalho, calcular horas extras e noturnas, controlar diárias e gerar um contracheque estimado.

## Recursos

- Registro de funcionário, empresa e CPF.
- Competência automática do dia 26 ao dia 25.
- Até seis entradas e saídas por dia.
- Cálculo de horas trabalhadas, extras e noturnas.
- Suporte a turnos que terminam no dia seguinte.
- Registro manual de diárias.
- Cálculo do salário-hora e das horas extras.
- Descontos configuráveis.
- Resumo mensal dos valores.
- Contracheque pronto para impressão ou PDF.
- Exportação para CSV.
- Exportação e importação do banco de dados em JSON.
- Salvamento automático no navegador.
- Interface adaptada para celulares e computadores.

## Como usar

1. Abra o arquivo `index.html` em um navegador.
2. Informe o nome, a empresa, o CPF e os dados da competência.
3. Preencha os horários de entrada e saída.
4. Informe as diárias nos dias em que foram pagas.
5. Configure salário, jornada, adicional de hora extra e descontos.
6. Confira os totais calculados automaticamente.

## Exportar dados

### Exportar CSV

Use o botão **Exportar CSV** para gerar uma planilha com os horários, totais, proventos e descontos.

### Exportar banco

Use o botão **Exportar banco** para salvar todos os dados da competência em um arquivo `.json`. Esse arquivo deve ser usado como cópia de segurança.

## Importar dados

1. Clique em **Importar banco**.
2. Selecione um arquivo JSON anteriormente exportado.
3. O sistema restaurará automaticamente os dados da competência salva.

## Armazenamento

Os dados são armazenados localmente no navegador através do `localStorage`. Eles não são enviados para um servidor.

Por segurança, exporte regularmente o banco de dados em JSON. Limpar os dados do navegador pode apagar os registros salvos localmente.

## Impressão do contracheque

Clique em **Imprimir / PDF** e escolha a opção de impressão ou “Salvar como PDF” no navegador.

## Estrutura

```text
index.html   Aplicação completa com HTML, CSS e JavaScript
resume.md    Resumo técnico do projeto
README.md    Manual do projeto
```

## Aviso

Os valores apresentados são estimativas para controle pessoal. O sistema não substitui a folha oficial da empresa, o eSocial, a convenção coletiva ou a conferência de um profissional contábil.
