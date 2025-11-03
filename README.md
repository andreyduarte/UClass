# Ideia
Esse é um projeto que visa auxiliar no planejamento de aulas particulares de inglês ao gerar exercícios temáticos sobre os interesses do aluno específico.

Cada Aula terá um tema (Past, Verbs, etc) e será formada por várias "telas". Cada tela funciona como um slide, no sentido que a aula é uma apresentação sequencial de telas. Elas podem conter texto, imagens ou a combinação de ambos. O projeto deve conter layouts pre-definidos de telas, tanto para a estrutura da apresentação (Título, Subtítulo, Fim, etc) quanto para exercícios (Multipla Escolha em texto, Associar Imagem com Palavras, Questão, etc).

O fluxo de uso deve ser pensado do ponto de vista do professor. Ele deve ter um painel onde pode visualizar suas aulas existentes. Ao clicar em uma aula, deve ver detalhes sobre ela, inclusive algumas ações como apresentar, editar e deletar.
Ao criar ou editar uma aula, o professor deve ser guiado por um processo passo-a-passo (wizard) onde ele pode definir o(s) tema(s) da aula, os tipos de exercícios e dar alguns direcionamentos para a geração da aula. O programa deve então usar a API de LLM para gerar um exercício naquele modelo usando conceitos, locais, objetos e eventos relacionados ao(s) tema(s). Durante a geração, detalhes devem ser dados sobre o processo, com uma barra de progresso, ou algo legal do tipo.
Após a geração, o professor deve poder revisar cada tela da aula, editá-las individualmente se desejar, e então salvar a aula finalizada.

O estilo das aulas deve ser minimalista, usando texto e imagens sobre fundos com cores.

# Tecnologias
- Backend: flask
- Frontend: js com tailwind

# Uso de LLM
O projeto deve usar uma LLM (Gemini) para gerar o conteúdo das telas da aula. A LLM deve ser chamada com prompts cuidadosamente construídos para garantir que o conteúdo gerado seja relevante, coerente e adequado para o nível do aluno, utilizando o output estruturado em JSON para tal.

A implementação deve seguir o exemplo abaixo, buscando a chave no arquivo .env.
```python
# To run this code you need to install the following dependencies:
# pip install google-genai

import base64
import os
from google import genai
from google.genai import types


def generate():
    client = genai.Client(
        api_key=os.environ.get("GEMINI_API_KEY"),
    )

    model = "gemini-2.5-pro"
    contents = [
        types.Content(
            role="user",
            parts=[
                types.Part.from_text(text="""INSERT_INPUT_HERE"""),
            ],
        ),
    ]
    generate_content_config = types.GenerateContentConfig(
        thinking_config = types.ThinkingConfig(
            thinking_budget=-1,
        ),
        image_config=types.ImageConfig(
            image_size="1K",
        ),
        response_mime_type="application/json",
    )

    for chunk in client.models.generate_content_stream(
        model=model,
        contents=contents,
        config=generate_content_config,
    ):
        print(chunk.text, end="")

if __name__ == "__main__":
    generate()
```