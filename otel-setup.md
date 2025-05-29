java -javaagent:/Users/nattapon.rat/Documents/workspace/783-apim/gs-gateway/opentelemetry-javaagent.jar \
-Dotel.javaagent.configuration-file=src/main/resources/application.properties \
-jar target/gs-gateway-0.0.1-SNAPSHOT.jar

java -jar target/gs-gateway-0.0.1-SNAPSHOT.jar

# curl http://localhost:8080/get

# curl --dump-header - --header 'Host: www.circuitbreaker.com' http://localhost:8080/delay/3

## ENV

OTEL_SERVICE_NAME=gateway-app
OTEL_TRACES_EXPORTER=jaeger
OTEL_EXPORTER_JAEGER_ENDPOINT=http://localhost:14250
OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4318
OTEL_JAVAAGENT_DEBUG=true
JAVA_TOOL_OPTIONS=-javaagent:/Users/nattapon.rat/Documents/workspace/783-apim/gs-gateway/opentelemetry-javaagent.jar

docker run --rm --name jaeger \
 -e COLLECTOR_OTLP_ENABLED=true \
 -p 16686:16686 \
 -p 4417:4317 \
 -p 4418:4318 \
 -p 5778:5778 \
 -p 9411:9411 \
 jaegertracing/jaeger:2.6.0

docker run --rm --name otel-lgtm\
 -p 3000:3000\
 -p 4317:4317\
 -p 4318:4318\
 -d\
 -i\
 -v $PWD/container/grafana:/data/grafana\
 -v $PWD/container/prometheus:/data/prometheus\
 -v $PWD/container/loki:/loki\
 -e GF_PATHS_DATA=/data/grafana\
 grafana/otel-lgtm:0.7.1
