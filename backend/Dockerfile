# ---------- Stage 1: build ----------
# Full JDK + Gradle 8.9 (the version scripts/bootstrap-gradle.sh pins).
# Using the image's own Gradle means we don't depend on the gitignored gradlew.
FROM docker.io/library/gradle:8.9-jdk21 AS build
WORKDIR /workspace

# Build files first: this layer (and the downloaded dependencies) stays cached
# as long as build.gradle.kts / settings.gradle.kts don't change.
COPY build.gradle.kts settings.gradle.kts ./
RUN gradle dependencies --no-daemon > /dev/null

# Then the sources; only this part reruns when code changes.
COPY src ./src
RUN gradle bootJar --no-daemon -x test

# ---------- Stage 2: runtime ----------
# Only a JRE (no compiler, no Gradle, no sources) -> much smaller image.
FROM docker.io/library/eclipse-temurin:21-jre
WORKDIR /app

# Run as an unprivileged user, not root.
RUN useradd --system --create-home instakill \
    && mkdir -p /app/media \
    && chown -R instakill:instakill /app
USER instakill

COPY --from=build /workspace/build/libs/instakill-0.1.0-SNAPSHOT.jar app.jar

EXPOSE 8080
ENTRYPOINT ["java", "-jar", "/app/app.jar"]
