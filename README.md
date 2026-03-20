<h1>Servidor HTTP Simples em Python com Testes no Postman</h1>

<p>
  Olá! Este projeto é uma demonstração de como criei um servidor HTTP básico usando as bibliotecas nativas do Python (sem frameworks externos). O objetivo foi entender como as requisições GET e POST funcionam "por baixo do capô" e como manipulá-las diretamente.
</p>

<h2>O Código do Servidor (Python)</h2>

<p>Abaixo está o código completo que utilizei para levantar o servidor. Eu usei as classes <code>HTTPServer</code> e <code>BaseHTTPRequestHandler</code> do módulo <code>http.server</code> do Python.</p>

<pre><code>
from http.server import HTTPServer, BaseHTTPRequestHandler

class Servidor(BaseHTTPRequestHandler):

    # Método GET: Responde a requisições de leitura.
    def do_GET(self):
        # Envia o código de status HTTP 200 (OK)
        self.send_response(200)
        # Finaliza os cabeçalhos da resposta
        self.end_headers()
        # Escreve o corpo da resposta em bytes
        self.wfile.write(b"Servidor funcionando com GET")

    # Método POST: Responde a requisições de envio de dados.
    def do_POST(self):
        # 1. Pega o tamanho dos dados enviados na requisição (do cabeçalho Content-Length)
        # Isso é necessário para saber quantos bytes ler.
        tamanho_dados = int(self.headers['Content-Length'])

        # 2. Lê os dados enviados no corpo da requisição
        # Lemos 'tamanho_dados' bytes do arquivo de entrada (rfile)
        dados = self.rfile.read(tamanho_dados)

        # 3. Mostra os dados recebidos no terminal (opcional, para depuração)
        # Decodificamos de bytes para string (UTF-8) para exibir.
        print(f"Dados recebidos via POST: {dados.decode('utf-8')}")

        # 4. Envia a resposta para o cliente
        self.send_response(200) # OK
        self.end_headers()
        self.wfile.write(b"Requisição POST recebida e processada com sucesso!")

# Configuração para rodar o servidor
# Endereço "0.0.0.0" permite conexões de qualquer IP na rede local.
# Porta escolhida: 8000.
# 'serve_forever()' mantém o servidor rodando até ser interrompido (Ctrl+C).
print("Servidor rodando em http://localhost:8000...")
HTTPServer(("0.0.0.0", 8000), Servidor).serve_forever()
</code></pre>

<h3>Explicação do que eu fiz:</h3>

<ul>
  <li><strong><code>do_GET(self)</code>:</strong> Quando o navegador ou o Postman faz um GET para <code>http://localhost:8000</code>, o servidor executa esta função. Eu configurei para responder apenas um texto simples ("Servidor funcionando com GET") e o código 200, que diz que está tudo certo.</li>
  <li><strong><code>do_POST(self)</code>:</strong> Esta foi a parte mais interessante. Quando um POST é feito (enviando dados), eu preciso ler o corpo da mensagem.
    <ol>
      <li>Primeiro, eu pego o cabeçalho <code>Content-Length</code> para saber o tamanho exato dos dados que foram enviados.</li>
      <li>Depois, eu uso <code>self.rfile.read()</code> para ler essa quantidade específica de bytes.</li>
      <li>Por fim, eu imprimo o que recebi no terminal do servidor (para eu ver que funcionou) e envio uma resposta de sucesso ("POST recebido") de volta para quem fez a requisição.</li>
    </ol>
  </li>
</ul>

<hr />

<h2>Testando com Postman</h2>

<p>Para verificar se tudo estava funcionando como esperado, usei o Postman para simular o cliente fazendo as requisições para o meu servidor rodando localmente.</p>

<h3>1. Testando o GET</h3>

<p>Aqui, eu simplesmente configurei o Postman para fazer uma requisição GET para <code>http://localhost:8000</code>. O resultado foi a mensagem que defini no método <code>do_GET</code>.</p>

<div align="center">
  <img width="1864" height="951" alt="Postman GET Request" src="https://github.com/user-attachments/assets/388f7376-93fe-475d-ae2c-01d49749e968" />
  <p><em>Imagem 1: Postman executando um GET e recebendo a resposta.</em></p>
</div>

<h3>2. Testando o POST</h3>

<p>Para o POST, o processo foi um pouco diferente. Eu mudei o método para POST no Postman, mantendo a URL. Na aba "Body" (Corpo), escolhi a opção "raw" (bruto) e selecionei "JSON" (embora o servidor leia qualquer texto). Escrevi uma mensagem simples em JSON para enviar. Ao clicar em "Send", o servidor leu os dados e me devolveu a resposta de sucesso.</p>

<div align="center">
  <img width="1816" height="970" alt="Postman POST Request" src="https://github.com/user-attachments/assets/6546a891-8953-4bbd-b896-adcb67b66fcc" />
  <p><em>Imagem 2: Postman executando um POST, enviando dados no corpo e recebendo a confirmação.</em></p>
</div>

<p>Este projeto foi muito útil para eu entender a base da comunicação HTTP antes de partir para frameworks mais complexos!</p>
