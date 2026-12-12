# Ring of Elysium — Pesquisa de desempacotamento de ativos

[Português](#português) · [English](#english) · [Projeto](../../README.md)

## Português

### Objetivo

Documentar os contêineres de ativos .sfc e .vfs de Ring of Elysium para preservação e pesquisa. Esta página organiza referências comunitárias; as observações abaixo ainda precisam de reprodução documentada pelo ROEFANTASTIC.

### Ferramentas e scripts citados

- [QuickBMS](https://aluigi.altervista.org/quickbms.htm): ferramenta de extração de contêineres.
- qq_sfc.bms: citado para arquivos .sfc.
- dzs_qq.bms: citado para arquivos .vfs.

A compatibilidade depende da versão do cliente, do contêiner e da revisão do script. Os scripts não estão incluídos neste repositório.

### Observações a validar

| Tema | Situação |
|------|----------|
| Criptografia e compressão | A referência relata proteção associada aos formatos da Tencent. Algoritmos e variantes não foram confirmados nesta documentação. |
| Nomes de arquivos | Algumas extrações podem produzir identificadores em vez dos nomes originais. Registrar o comportamento por versão. |
| Conteúdo Lua | A referência relata scripts de interface e configurações. Cada identificação deve ser acompanhada de evidência reproduzível. |
| Código do servidor | Recursos do cliente não demonstram a presença da implementação autoritativa do servidor. Não inferir seu funcionamento apenas desses arquivos. |

### Problemas e registro de testes

Mudanças entre versões podem invalidar scripts. Falha de extração não prova, por si só, mudança de criptografia. Para cada teste, registrar versão do cliente, SHA-256 do contêiner, tamanho, versão e origem da ferramenta, revisão do script, resultado e erro observado. Não publicar conteúdo proprietário extraído.

### Referências

- [Pesquisa comunitária indicada](https://github.com/general-rj45/roe-revival-initiative/tree/main/research/unpacking).
- [Tópico histórico do ZenHAX indicado na referência](http://zenhax.com/viewtopic.php?f=9&t=10346).

Contribua com resultados reproduzíveis pelas Issues. Use somente materiais que você tenha autorização para analisar e compartilhar.

---

## English

### Purpose

Document Ring of Elysium .sfc and .vfs asset containers for preservation and research. This page organizes community references; the observations below still require documented reproduction by ROEFANTASTIC.

### Referenced tools and scripts

- [QuickBMS](https://aluigi.altervista.org/quickbms.htm): archive extraction tool.
- qq_sfc.bms: referenced for .sfc files.
- dzs_qq.bms: referenced for .vfs files.

Compatibility depends on the client version, container and script revision. These scripts are not included in this repository.

### Observations to validate

| Topic | Status |
|-------|--------|
| Encryption and compression | The reference reports protection associated with Tencent formats. Specific algorithms and variants have not been confirmed in this documentation. |
| File names | Some extractions may produce identifiers instead of original names. Record behavior per version. |
| Lua content | The reference reports interface scripts and configuration data. Each identification requires reproducible evidence. |
| Server implementation | Client resources do not establish the presence of authoritative server implementation. Do not infer its behavior from these files alone. |

### Known issues and test records

Version changes may invalidate extraction scripts. Extraction failure alone does not establish a change in encryption. Record the client version, container SHA-256 and size, tool version and source, script revision, result and observed error. Do not publish extracted proprietary content.

### References

- [Suggested community research](https://github.com/general-rj45/roe-revival-initiative/tree/main/research/unpacking).
- [Historical ZenHAX thread cited by the reference](http://zenhax.com/viewtopic.php?f=9&t=10346).

Contribute reproducible results through Issues. Analyze and share only material you are authorized to use.
