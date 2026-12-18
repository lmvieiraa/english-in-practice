# Inglês na prática

App de uma página para estudar inglês praticando: ouvindo, falando e escrevendo. Cada tópico fica em uma aba própria.

## Abas

- **Palavras**: cerca de 190 das palavras mais comuns do inglês, com tradução, classe gramatical, frase de exemplo, áudio e pronúncia aproximada escrita em português (ex.: *what* → uát). Tem busca, filtro por classe e o modo "Esconder tradução" para se testar.
- **Verbos e tempos**: as regras do presente simples, do passado simples e do futuro com *will* (afirmativa, negativa e pergunta) e uma tabela com cerca de 90 verbos comuns (base, 3ª pessoa, passado, particípio e futuro). Ao clicar em um verbo aparecem frases de exemplo com áudio. Inclui um treino rápido ("Qual o passado de *buy*?").
- **Regra do -ED**: os três sons do -ed (/t/, /d/, /ɪd/) com a explicação, a pronúncia aproximada e um exercício de colocar palavras ou frases na coluna certa, arrastando, clicando ou respondendo por voz.
- **Hacks**: começos de frase prontos (*I have to…*, *I'd like to…*, *I'm going to…*), conectores para ligar ideias e frases para ganhar tempo ou pedir ajuda, estruturas para respostas de entrevista (*I've been working…*, *I improved…*), em 14 grupos e com cerca de 130 exemplos com áudio. Tem um treino em que você vê a frase em português e diz em inglês.
- **Fala**: você ouve uma frase, fala e vê quais palavras foram reconhecidas, com nota em porcentagem. Há mais de 100 frases de trabalho, dia a dia e viagem, frases com -ED e um treino de entrevista com perguntas frequentes e respostas sugeridas.
- **Escrita**: ditado (ouça e escreva) e tradução (português → inglês), com correção palavra por palavra.

## Como usar

O app é um único arquivo: `index.html`. Abra-o em qualquer navegador.

- **Áudio:** no seletor de voz do topo dá para escolher entre as vozes do Claude (quando o app está aberto no claude.ai) e as vozes em inglês do navegador. As melhores costumam ser as "Natural" do Edge e as "Google" do Chrome. Em "Voz automática", o app escolhe a melhor disponível.
- **Respostas por voz:** no claude.ai, usam o reconhecimento de fala do Claude (Chrome, Edge ou app Claude para desktop). Fora do Claude, usam o reconhecimento de fala do próprio navegador, que existe no Chrome e no Edge e pede permissão para o microfone na primeira vez. Em navegadores sem esse recurso, como o Firefox, os botões de microfone ficam escondidos e o resto continua funcionando.
- **Progresso:** o contador de acertos do dia fica salvo só no navegador de cada pessoa.

## Editar o conteúdo

Palavras, verbos, palavras com -ED, frases e pronúncias ficam em listas no próprio `index.html`, uma por linha e com campos separados por `|`:

- `WORDS`: `palavra|classe|tradução|frase de exemplo`
- `PRON`: `palavra|pronúncia aproximada`
- `VERBS`: `base|passado|particípio|tradução|complemento da frase de exemplo`
- `ED`: `palavra no passado|t, d ou id|tradução|frase`
- `DECKS`: `frase em inglês|tradução`
