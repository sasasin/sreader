FROM maven:3.10.2-eclipse-temurin-25

WORKDIR /workspace
COPY pom.xml /workspace/pom.xml
COPY app/pom.xml /workspace/app/pom.xml
# Playwright bundles a Node.js driver binary. Official Node.js Linux binaries
# link against libatomic.so.1 since Node.js 25, and the maven base image does
# not ship that library, so install it before running the Playwright CLI.
RUN apt-get update \
    && apt-get install -y --no-install-recommends libatomic1 \
    && rm -rf /var/lib/apt/lists/*

ENV PLAYWRIGHT_BROWSERS_PATH=/ms-playwright
RUN mvn -pl app org.codehaus.mojo:exec-maven-plugin:3.8.0:java \
    -Dexec.mainClass=com.microsoft.playwright.CLI \
    -Dexec.args="install --with-deps chromium"
ENV PLAYWRIGHT_SKIP_BROWSER_DOWNLOAD=1

WORKDIR /app
COPY app/target/sreader-app-0.0.1-SNAPSHOT.jar /app/app.jar
RUN mkdir -p /var/lib/sreader/content-text

ENTRYPOINT ["java", "-jar", "/app/app.jar"]
