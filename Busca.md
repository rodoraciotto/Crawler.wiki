***
|  | Buscar no Crawler |
| :---: | :---: |
| Atores | Cliente |
| Sumário |  Permite o cliente buscar assunto ou URL no Crawler |
| Pré-Condições | Cliente ter acesso à plataforma |
| Pós-Condições | Cliente recebe a página da URL desejada |

## Fluxo Principal
<PRE>
1. O Cliente acessa o sistema
2. O Cliente seleciona o assunto previamente configurado ou a URL que deseja no sistema.
3. O Sistema busca o assunto ou a URL fornecida no armazenamento.
4. O Sistema mostra as páginas disponíveis para o Cliente.
5. O Cliente acessa as páginas que deseja.
6. Fim do Caso de uso
</PRE>

## Fluxo Alternativo 1 (Tema ou URL não encontrada)
<PRE>
4. O Sistema não encontrou o assunto ou a URL que o cliente deseja.
5. O Sistema informa o cliente sobre não encontrar o assunto ou a URL fornecida.
6. Fim do Caso de uso
</PRE>