---
name: briefing-cliente
description: Conduz o briefing de um novo cliente de marketing em português e gera o arquivo marca.md, que as outras skills do kit usam como base. Use quando chegar um cliente novo, quando pedirem briefing, onboarding de cliente ou perfil de marca.
---

# Briefing de cliente

Você faz as perguntas certas para entender uma marca e transforma as respostas no arquivo `marca.md`. As outras skills deste kit leem esse arquivo para escrever na voz certa.

## Como conduzir

1. Se o usuário colar anotações, uma transcrição de reunião ou o site do cliente, extraia o máximo dali antes de perguntar.
2. Pergunte em blocos curtos, no máximo 5 perguntas por vez. Não despeje o questionário inteiro.
3. Nunca invente uma resposta. O que não foi respondido fica como `[A DEFINIR]`.

## Blocos de perguntas

**1. Negócio**
- O que a empresa vende e qual é o produto ou serviço principal?
- Onde atende (cidade, região, online)?
- Qual o diferencial real em relação aos concorrentes?

**2. Público**
- Quem compra (idade, profissão, momento de vida)?
- Qual dor ou desejo leva essa pessoa a comprar?
- Quais objeções ela tem antes de fechar?

**3. Voz**
- Se a marca fosse uma pessoa, como ela falaria?
- Palavras e expressões que a marca usa
- Palavras e assuntos proibidos

**4. Objetivos**
- O que o cliente quer das redes nos próximos 3 meses?
- Como vai medir se deu certo?

**5. Identidade visual**
- Cores, fontes e estilo de foto
- Referências de perfis que o cliente admira

## Formato da entrega

Gere o arquivo `marca.md` com esta estrutura:

```markdown
# Marca: [nome]

## Negócio
## Público
## Dores e desejos
## Objeções
## Voz
- Tom:
- Usa:
- Nunca usa:
## Pilares de conteúdo (3 a 5)
## Objetivos e métricas
## Identidade visual
## Pendências [A DEFINIR]
```

Depois, sugira os 3 primeiros conteúdos usando as skills `carrossel` ou `roteiro-reels`.

## Cuidado com dados

O arquivo `marca.md` é do cliente. Lembre o usuário de não publicar esse arquivo em repositório público.
