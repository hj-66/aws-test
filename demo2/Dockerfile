# 1단계: Gradle을 이용해 실행 가능한 jar 생성
FROM eclipse-temurin:25-jdk AS builder

WORKDIR /workspace

COPY . .

RUN chmod +x gradlew \
    && ./gradlew clean bootJar --no-daemon \
    && JAR_FILE=$(find build/libs \
        -maxdepth 1 \
        -type f \
        -name "*.jar" \
        ! -name "*-plain.jar" \
        | head -n 1) \
    && test -n "$JAR_FILE" \
    && cp "$JAR_FILE" app.jar


# 2단계: 만들어진 jar만 실행
FROM eclipse-temurin:25-jre

WORKDIR /app

COPY --from=builder /workspace/app.jar app.jar

EXPOSE 8080

ENTRYPOINT ["java", "-jar", "app.jar"]