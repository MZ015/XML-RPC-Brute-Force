# 🔐 XML-RPC `system.multicall` — Estudo de Caso

Script educacional para **estudantes de Cybersecurity** demonstrarem como o `system.multicall` do XML-RPC do WordPress pode agrupar várias tentativas de autenticação em uma única requisição HTTP.

> ⚠️ **Uso exclusivamente educacional e autorizado.** Utilize apenas em laboratórios ou sistemas com permissão formal do proprietário.

## 🎯 O que o script faz

1. Lê usuários e senhas de dois arquivos `.txt`.
2. Gera todas as combinações possíveis (`usuário × senha`).
3. Monta **um único POST** para `/xmlrpc.php` via `system.multicall`, chamando `wp.getUsersBlogs` para cada combinação.
4. Interpreta a resposta XML-RPC e grava **somente credenciais válidas** em `LOG.txt`.

## 📄 Arquivos `.txt`

Coloque na mesma pasta do script:

| Arquivo | Conteúdo |
|---|---|
| `usuarios.txt` | Um usuário por linha |
| `senhas.txt` | Uma senha por linha |

- Codificação: UTF-8 (com ou sem BOM).
- Linhas vazias e linhas iniciadas por `#` são ignoradas.
- Evite nomes com `:` no usuário, pois o `LOG.txt` usa o formato `usuario:senha`.

## 🎯 Onde configurar o alvo

Abra `system.multicall.py` e altere a constante `ALVO`:

```python
ALVO = "https://seu-site.com.br/xmlrpc.php"
```
## 🚀 Como usar

```bash
# 1) Simular (não envia nada)
py system.multicall.py

# 2) Enviar lote pequeno
py system.multicall.py --enviar

# 3) Enviar lote maior (ex.: 2.290 senhas)
py system.multicall.py --enviar --forcar-envio

# 4) Apontar para outro alvo
py system.multicall.py --url https://exemplo.com/xmlrpc.php --enviar --forcar-envio
```

## ✅ Compatibilidade

- Validado em **WordPress 7.2** com XML-RPC ativo.
- Deve funcionar em versões anteriores do WordPress que mantenham `xmlrpc.php`, `system.multicall` e `wp.getUsersBlogs` habilitados — **não testado** em todas.
- Não funciona se o XML-RPC estiver desativado, bloqueado por WAF/plugin de segurança ou se o método de autenticação não existir.
- Requer **Python 3** (somente biblioteca padrão).

## 🚧 Limitações conhecidas

- **Limite de ~1 MB por requisição:** lotes grandes costumam ser rejeitados pelo nginx/PHP. Na prática, o XML de 3 MB retornou `-32700 parse error`; lotes menores (~950 KB) passaram. Divida as senhas em partes de ~3.300 linhas por usuário.
- **Um usuário por vez:** use apenas uma linha em `usuarios.txt`. Vários usuários multiplicam o tamanho do XML e estouram o limite.
- **Rate limit / bloqueio (`403`, `429`, `503`):** firewalls e plugins como o AIOS podem bloquear o IP após poucas tentativas.
- **Timeout de 30 s:** lotes grandes podem estourar o tempo do cliente mesmo que o servidor continue processando.
- **Escopo da prova:** o script testa apenas `wp.getUsersBlogs`; não faz enumeração de usuários, nem outros métodos.
- **`LOG.txt` em texto puro:** armazena `usuario:senha` das credenciais válidas. Trate como evidência sensível e **não** faça commit no repositório.

## 📌 Saída

- **Terminal:** status HTTP, total de respostas, falhas e sucessos.
- **`LOG.txt`:** criado/atualizado **apenas** se houver credencial válida, sem duplicar linhas.
