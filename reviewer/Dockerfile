# syntax=docker/dockerfile:1@sha256:572cebbc2b15e6f84c077742952674889cb63cd5e9b80abdffcbe587b6f19183
FROM ghcr.io/plume-works/core:edge@sha256:c3debfc21dab9224e898e6ea363851f3d0aaeb2a6208b56f2d0561db7f0dd3dc

# renovate: datasource=git-refs depName=https://github.com/plume-works/agent-devcontainer currentValue=main
ARG AGENTDEV_COMMIT=72c2e2eb1a6bae2c4e3df9954b459b545101008d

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
