# msc-data-visualization
Data Visualization coursework and projects from the MSc in Data Science (2026/2027) at the University of Milano-Bicocca. Exploring visual analytics, storytelling with data, and interactive charts.

## License

All original content in this repository (code, text, charts and derived data) is licensed under the
[Creative Commons Attribution 4.0 International License (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).
See the [LICENSE](LICENSE) file for the full legal text. The TSE source data keep their own license (CC BY, see below).

### Data sources

All raw data come from the [Portal de Dados Abertos do TSE](https://dadosabertos.tse.jus.br/)
(Tribunal Superior Eleitoral, Brazil), 2026 general election, published under the CC BY license (as stated on each dataset page).
Datasets are linked by candidate and municipality codes.

The raw files are not versioned (`data/raw/` is in `.gitignore`): they are large and contain personal data.
To reproduce the analysis, download the zips below and extract them into `data/raw/`.

| Dataset | Used for | Dataset page | Direct download |
|---|---|---|---|
| Campaign finance (prestação de contas eleitorais, candidates) | Campaign spending | [prestacao-de-contas-eleitorais-2026](https://dadosabertos.tse.jus.br/dataset/prestacao-de-contas-eleitorais-2026) | [prestacao_de_contas_eleitorais_candidatos_2026.zip](https://cdn.tse.jus.br/estatistica/sead/odsele/prestacao_contas/prestacao_de_contas_eleitorais_candidatos_2026.zip) |
| Candidates (consulta_cand) | Candidate attributes | [candidatos-2026](https://dadosabertos.tse.jus.br/dataset/candidatos-2026) | [consulta_cand_2026.zip](https://cdn.tse.jus.br/estatistica/sead/odsele/consulta_cand/consulta_cand_2026.zip) |
| Results by municipality and zone (votacao_candidato_munzona) | Votes per candidate | [resultados-2026](https://dadosabertos.tse.jus.br/dataset/resultados-2026) | [votacao_candidato_munzona_2026.zip](https://cdn.tse.jus.br/estatistica/sead/odsele/votacao_candidato_munzona/votacao_candidato_munzona_2026.zip) |
| Electorate profile (perfil_eleitorado) | Registered voters per municipality | [eleitorado-2026](https://dadosabertos.tse.jus.br/dataset/eleitorado-2026) | [perfil_eleitorado_2026.zip](https://cdn.tse.jus.br/estatistica/sead/odsele/perfil_eleitorado/perfil_eleitorado_2026.zip) |

- Source: Tribunal Superior Eleitoral (TSE), Portal de Dados Abertos — https://dadosabertos.tse.jus.br/
- License: CC BY
- Download date: 2026-12-21
- Changes: the data were filtered, cleaned and aggregated for this project (see `preliminary_eda.ipynb` and `data/preliminary_eda/`).
