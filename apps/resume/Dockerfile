FROM python:3.12-slim AS builder

WORKDIR /build

RUN apt-get update \
    && apt-get install -y --no-install-recommends git \
    && rm -rf /var/lib/apt/lists/*

COPY apps/resume/requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt

COPY mkdocs.yml .
COPY docs/ docs/

COPY private/resume.md docs/index.md
COPY private/resume.pdf docs/resume.pdf

# Initialize a temporary Git repository for Shadcn
RUN git init \
    && git -c user.name="Builder" \
           -c user.email="builder@localhost" \
           commit --allow-empty -m "Initialize build"

RUN mkdocs build --strict


FROM nginx:alpine

COPY apps/resume/nginx.conf \
    /etc/nginx/conf.d/default.conf

COPY --from=builder /build/site/ \
    /usr/share/nginx/html/

EXPOSE 80