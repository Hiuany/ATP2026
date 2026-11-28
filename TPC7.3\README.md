# TPC7.3

## Autor
- Nome: Hiuany Drummond
- ID: A115794
- Foto: <img width="1536" height="1024" alt="938bca37-1e4f-42d0-b5d2-975408df7609" src="https://github.com/user-attachments/assets/04117539-1bf6-4d1d-9629-edc1061ee7fb" />
## Resumo
Definir as funções de manipulação e consulta da rede social.

```pyhton
def quantosPost(redeSocial):
    return len(redeSocial)


def postsAutor(redeSocial, autor):
    res = []
    for post in redeSocial:
        if post['autor'] == autor:
            res.append(post)
    return res


def autores(redeSocial):
    res = []
    for post in redeSocial:
        if post['autor'] not in res:
            res.append(post['autor'])
    return sorted(res)


def insPost(redeSocial, conteudo, autor, dataCriacao, comentarios):
    maior = 0
    for post in redeSocial:
        num = int(post['id'][1:])
        if num > maior:
            maior = num
    novo = {
        'id': 'p' + str(maior + 1),
        'conteudo': conteudo,
        'autor': autor,
        'dataCriacao': dataCriacao,
        'comentarios': comentarios,
    }
    redeSocial.append(novo)
    return redeSocial


def remPost(redeSocial, id):
    res = []
    for post in redeSocial:
        if post['id'] != id:
            res.append(post)
    return res


def postsPorAutor(redeSocial):
    dist = {}
    for post in redeSocial:
        autor = post['autor']
        if autor in dist:
            dist[autor] = dist[autor] + 1
        else:
            dist[autor] = 1
    return dist


def comentadoPor(redeSocial, autor):
    res = []
    for post in redeSocial:
        for c in post['comentarios']:
            if c['autor'] == autor:
                res.append(post)
    return res

```
