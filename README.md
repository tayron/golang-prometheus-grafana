# Monitorando sua aplicação em Golang com Prometheus e Grafana

![Imagem do Grafana](print.png)

[Artigo](https://medium.com/@alcbotta/monitoring-you-golang-server-with-prometheus-and-grafana-97e64bb1d0e9)

Aplicação simples onde é usado Prometheus para coletar informações da aplicação e usar o Grafana para visualizar as informações coletadas,
neste exemplo há um container server simulando requisições para o endpoint de consulta e criação de usuário, para que as métricas desses serviços sejam armazenadas no **Prometheus** e exibidos no **Grafana**.

## Como rodar a aplicação
```sh
./run.sh
```

Remove todos os containers e sobre eles denovo com base no arquivo **docker-compose.yml** e exibe os logs do container **server**

### Prometheus
URL: [http://localhost:9090/tsdb-status](http://localhost:9090/tsdb-status)
Localhost para ser configurado na fonte de dados no Graphana: 
```sh prometheus:9090```

### Graphana 
URL: [http://localhost:3000](http://localhost:3000)

Para configurar host do prometheus, no host configurar: ```sh http://prometheus:9090 ```

