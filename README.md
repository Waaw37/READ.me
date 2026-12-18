# READ.me
Aula de Simular um Malware de Captura de Dados Simples em Python e Aprendendo a se Proteger

Projeto prático de cibersegurança defensiva e análise de comportamento de malware em ambiente controlado, utilizando criptografia simétrica com a biblioteca `cryptography` (`Fernet`).

> **Aviso de uso ético:** Este repositório tem finalidade exclusivamente acadêmica e de laboratório. Execute apenas em pastas de teste descartáveis (como `test_files/`) e nunca em sistemas reais ou dados sensíveis.

## Estrutura do Repositório

* `ransoware.py`: Gera a chave simétrica (`chave.key`), percorre recursivamente o diretório `test_files/` ignorando `ransoware.py` e arquivos `.key`, criptografa os arquivos encontrados e gera o aviso `LEIA ISSO.txt`[cite: 10, 11].
* `descriptografar.py`: Carrega a chave de `chave.key`, localiza os arquivos em `test_files/` (com os mesmos filtros de exclusão) e reverte a criptografia com `Fernet.decrypt()`[cite: 9].
* `LEIA ISSO.txt`: Modelo de nota de resgate simulada criada durante a execução do script[cite: 10].
* `chave.key` *(anexo/referência)*: Chave Fernet associada ao laboratório (`VdgnFVe7LzOEO-Is6NCLZ4hN4udyQZMgUnRvGDlFqJo=`)

Agradecimentos
Agradeço à professora Isadora Ferrão pela orientação, pelo apoio e pelas contribuições durante o desenvolvimento deste trabalho.
