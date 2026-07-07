FROM alpine

RUN apk add curl

RUN addgroup -S appgroup && adduser -S appuser -G appgroup

COPY smoke-test.sh smoke-test.sh

USER appuser

CMD ["sh", "smoke-test.sh", "http://app:3000"]