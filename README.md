# Extrator de Pagamentos Banrisul

Ferramenta web para importar os relatórios PDF de **Consulta Operações / Emite Recibos** do Banrisul Office Banking e transformar os títulos pagos em tabela, com exportação para Excel, CSV e PDF.

- Todo o processamento acontece no navegador: o PDF **não é enviado** para nenhum servidor.
- Decodifica o valor original do boleto/guia pela linha digitável e calcula desconto ou juros.
- Calcula a data de vencimento dos boletos pelo fator de vencimento (regra Febraban, incluindo o reinício de 22/02/2025) e mostra se foi pago antes, no dia ou com atraso (considerando fins de semana e feriados bancários nacionais).
- Confere a quantidade e o total extraídos com o rodapé "Efetuados" do PDF.

Acesse em: https://ckipper22.github.io/extrator-pagamentos-banrisul/
