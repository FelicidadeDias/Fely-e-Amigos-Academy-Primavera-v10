# Fely ERP V10 — edição local

Aplicação PWA de gestão empresarial para Android, com armazenamento no dispositivo e suporte de utilização offline.

## Módulos
- Comercial: clientes, fornecedores, vendas, compras e artigos.
- Financeiro: tesouraria, caixa, despesas e relatórios.
- Contabilidade: plano de contas de referência PGC Angola, lançamentos de dupla contrapartida, balancete, activos e períodos contabilísticos.
- Fiscalidade: cadastro de operações fiscais, parametrização de taxas, apuramento auxiliar do IVA e preparação de dados SAF-T (AO).
- Segurança: cópia de segurança e restauro local em JSON.

## Instalação
Abra a página no Chrome Android com Internet na primeira utilização e escolha Instalar aplicação / Adicionar ao ecrã inicial. Depois, a interface e os dados locais funcionam offline.

## Importante — conformidade
O sistema é uma ferramenta de gestão e preparação contabilística. Não é software certificado/validado pela AGT, não transmite facturas à plataforma fiscal, não assina documentos com certificação fiscal e o pacote SAF-T exportado é apenas uma preparação interna, não um ficheiro oficial validado. A emissão fiscal e a submissão SAF-T exigem integração, validação e certificação segundo os requisitos aplicáveis.

Referências legais de implementação: PGC aprovado pelo Decreto n.º 82/01; Regime Jurídico das Facturas aprovado pelo Decreto Presidencial n.º 71/25; estrutura SAF-T (AO) indicada no Decreto Executivo n.º 317/20. As taxas de IVA predefinidas são apenas parâmetros de referência e devem ser confirmadas segundo o enquadramento de cada contribuinte e a legislação em vigor.

## Dados
Os registos são armazenados no IndexedDB do próprio telefone. Não há sincronização automática entre dispositivos. Faça cópias de segurança frequentes.
