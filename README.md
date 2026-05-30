# Sync TCP Echo (std)

## Description
Implement a blocking TCP echo server using std::net for one client at a time, then refactor to thread-per-connection. Compare with your tokio echo server in README.

## Grading Rubric
- Blocking echo server works for single client
- Thread-per-connection variant handles multiple clients
- README compares sync vs async approach
- cargo test uses local TCP loopback
