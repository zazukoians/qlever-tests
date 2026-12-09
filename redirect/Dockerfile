FROM docker.io/denoland/deno:2.9.9

EXPOSE 7003
WORKDIR /app

USER deno

COPY main.ts ./
RUN deno cache main.ts

CMD [ "run", "--allow-net", "--allow-env", "main.ts" ]
