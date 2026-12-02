# Portfólio de tecnologia para o setor público

Dois projetos municipais voltados a quem precisa registrar uma solicitação, acompanhar uma resposta ou consultar informações sobre recursos públicos.

## Ouvidoria Municipal

O cidadão registra uma manifestação, envia anexos e acompanha a resposta pelo número de protocolo. Do lado da prefeitura, a equipe de ouvidoria faz a triagem, encaminha a manifestação à secretaria responsável e acompanha a resposta até a aprovação, quando aplicável.

O portal do cidadão e os painéis internos usam JavaScript e se comunicam com serviços Python/FastAPI por meio de um gateway. A aplicação usa Docker e Nginx e inclui a transição de SQLite para PostgreSQL.

## Portal de Emendas Parlamentares

O portal de transparência permite consultar emendas por ano, origem, autor, objeto e situação. A consulta reúne indicadores financeiros, detalhamento de registros e exportação dos resultados filtrados em PDF, XLSX e CSV. A área administrativa permite manter os registros e seus anexos.

A interface usa React, TypeScript e Vite. A API usa Node.js com Express e armazena os registros em PostgreSQL. A consulta exibe uma tabela no desktop e cartões no celular.
