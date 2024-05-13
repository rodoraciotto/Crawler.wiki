***
|  | Inserir URLs no Crawler |
| :---: | :---: |
| Atores | Cliente |
| Sumário |  Permite o cliente inserir URLs no Crawler |
| Pré-Condições | Cliente ter acesso à plataforma |
| Pós-Condições | Sistema coleta as URLs |

## Fluxo Principal
<PRE>
1. O Autor acessa o sistema
2. O Autor insere as URLs que serão adicionadas no sistema.
3. O Sistema verifica as URLs.
4. O Sistema verifica se há URLs duplicadas comparando-as com as já armazenadas pelo sistema (DEDUP), URLs duplicadas não serão adicionadas novamente no sistema.
5. O Sistema organiza as URLs por assunto.
6. O Sistema armazena as URLs no banco de dados ou no cache.
7. O Sistema informa do sucesso da adição das URLs inseridas.
8. Fim do Caso de uso.
</PRE>

## Fluxo Alternativo 1 (URLs não acessáveis)
<PRE>
4. O Sistema não consegue acessar a/as URLs inseridas.
5. O Sistema informa do não acesso as URLs ao cliente. 
6. Fim do Caso de uso
</PRE>