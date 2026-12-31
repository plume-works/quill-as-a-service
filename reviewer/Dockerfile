# syntax=docker/dockerfile:1@sha256:572cebbc2b15e6f84c077742952674889cb63cd5e9b80abdffcbe587b6f19183
FROM ghcr.io/plume-works/core:edge@sha256:ec91577a4f58ac0b47a37f8068655c31a9dbd4ee325189b4ea0c22246996f547

# renovate: datasource=git-refs depName=https://github.com/plume-works/agent-devcontainer currentValue=main
ARG AGENTDEV_COMMIT=93c72053737607cd1d5a8ce889ddf0efeb12616d

RUN git init -q /opt/agent-devcontainer \
  && git -C /opt/agent-devcontainer fetch -q --depth 1 \
    https://github.com/plume-works/agent-devcontainer.git "${AGENTDEV_COMMIT}" \
  && git -C /opt/agent-devcontainer checkout -q --detach FETCH_HEAD

COPY reviewer/review.py /usr/local/bin/review
# The review's result, which the service copies out of the stopped container.
RUN install -d -o dev -g dev /review
# Managed settings outrank any other source, and the reviewer cannot write them.
COPY reviewer/settings.json /etc/claude-code/managed-settings.json

USER dev
WORKDIR /home/dev
RUN claude plugin marketplace add /opt/agent-devcontainer \
  && claude plugin install agentdev@agent-devcontainer --scope user
COPY --chown=dev:dev reviewer/skills/quill-review /home/dev/.claude/skills/quill-review

ENTRYPOINT ["/usr/local/bin/review"]
