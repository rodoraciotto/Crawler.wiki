***
|  | Inserir URLs no Crawler |
| :---: | :---: |
| Atores | Cliente |
| Sumário |  Permite o cliente inserir URLs no Crawler |
| Pré-Condições | Cliente ter acesso à plataforma |
| Pós-Condições | Sistema coleta as páginas das URLs inseridas |

## Fluxo Principal
<PRE>
1. O Autor acessa o sistema
2. O Autor insere as URLs que serão adicionadas no sistema.
3. O Sistema valida as URLs.
4. O sistema percorre as URLs, investigando todas suas ramificações.
5. O Sistema verifica se há URLs duplicadas comparando-as com as já armazenadas pelo sistema (DEDUP).
6. Após filtrar as URLs duplicadas.
7. O Sistema analisará as informações de dentro das URLs.
8. O Sistema organiza as URLs por assunto configurado previamente pelo Usuário.
9. O Sistema armazena as URLs no banco de dados ou no cache.
10. O Sistema informa do sucesso da adição das URLs inseridas.
11. Fim do Caso de uso.
</PRE>

## Fluxo Alternativo 1 (URLs não acessáveis)
<PRE>
4. O Sistema não consegue acessar a/as URLs inseridas.
5. O Sistema informa do não acesso as URLs ao cliente. 
6. Fim do Caso de uso
</PRE>

## Fluxo Alternativo 2 (URLs Duplicadas)
<PRE>
4. O Sistema encontra as URLs Duplicadas.
5. O Sistema remove todas as URLs Duplicas.
6. O Sistema analisará as informações de dentro das URLs.
7. O Sistema organiza as URLs por assunto configurado previamente pelo Usuário.
8. O Sistema armazena as URLs no banco de dados ou no cache.
9. O Sistema informa do sucesso da adição das URLs inseridas.
10. Fim do Caso de uso.
</PRE>