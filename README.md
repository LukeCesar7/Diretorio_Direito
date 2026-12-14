# Lista de Presença | Diretório Acadêmico de Direito (UNIFG)

> Registra a presença em palestras e gera a lista em PDF, para evitar a emissão indevida de certificados.

**[Acessar o sistema](https://diretorio-direito.vercel.app/)**

![Tela do sistema preenchida com dados fictícios](img/6529DE1D-C188-44BB-B340-70F581596D20_1_201_a.jpeg)

## Como rodar

Requer Git, Python 3 e conexão com a internet.

```bash
git clone https://github.com/LukeCesar7/Diretorio_Direito.git
cd Diretorio_Direito
python -m http.server 8000
```

Depois, abra <http://localhost:8000>. Em alguns sistemas, o comando é `python3`.

## Como usar

1. Cada participante informa o **nome** (obrigatório), a matrícula e o e-mail (opcionais) e clica em **Confirmar Presença**.
2. O organizador preenche **Palestrante(s)** e **Tema(s)**.
3. Ao final do evento, clica em **Lista de Participantes/PDF** para baixar o arquivo `dad_lista.pdf`.

> ⚠️ **Não recarregue nem feche a página antes de baixar o PDF.** Os registros ficam apenas na memória do navegador e serão perdidos.

## Stack e decisões

| Escolha | Em vez de | Por quê |
|---|---|---|
| HTML, CSS e JavaScript puros | React ou outro framework | É uma única tela, sem etapa de build e fácil de manter. |
| [jsPDF](https://github.com/parallax/jsPDF) 2.5.1 | Gerar o PDF em um servidor | O arquivo é criado no próprio navegador. |
| Dados em memória | Banco de dados | Dispensa back-end e não armazena dados pessoais em servidor. |
| Vercel | Intranet da faculdade | O acesso não depende da infraestrutura da instituição. |

O jsPDF e a fonte são carregados de CDNs. Por isso, a página precisa de internet ao ser aberta e ainda não é totalmente offline.

## O que eu faria diferente

- **Salvar os registros no navegador** (`localStorage`), para que uma atualização da página não apague a lista.
- **Funcionar offline de verdade**, incluindo o jsPDF no projeto e usando um *service worker*.
- **Validar os registros**, bloqueando duplicados e e-mails em formato inválido.
- **Confirmar a identidade do participante**, por exemplo com um código exibido no auditório. Hoje, qualquer nome digitado é aceito.
- **Melhorar o PDF**, repetindo o cabeçalho em cada página e quebrando textos longos.

## Créditos

- Desenvolvimento: [Luquian César](https://github.com/LukeCesar7)
- Presidência do Diretório Acadêmico: Marcela Lira

## Licença

Distribuído sob a [licença MIT](LICENSE).
