FROM mcr.microsoft.com/devcontainers/base:ubuntu

# Install packages at build time (no sudo needed at runtime)
RUN apt-get update && apt-get install -y \
    iptables \
    dnsutils \
    && rm -rf /var/lib/apt/lists/*

# Copy firewall script
COPY setup-firewall.sh /usr/local/bin/setup-firewall.sh
RUN chmod +x /usr/local/bin/setup-firewall.sh

# Copy entrypoint
COPY entrypoint.sh /usr/local/bin/entrypoint.sh
RUN chmod +x /usr/local/bin/entrypoint.sh

ENTRYPOINT ["/usr/local/bin/entrypoint.sh"]
CMD ["sleep", "infinity"]
