## Fault 1: Linkwatch.py arguements swapped in summarize
Symptom: uptime_percent is wrong as it shows 133.3 instead of 75.0

Cause: uptime_percent(up,total) expects the up count first, but gets the total devices count instead

Fix: uptime_percent(len(up), len(records))

Prevent: use keyword arguements (up=..., total=...) and add a test where up is not equal to total

## Fault 2: Linkwatch down list not sorted
Syptom: down  omes back in log order(sw03-01)

Cause: The docstring says "sorted list of the devices that are down", but the code builds a plain list comprehensions 

Fix: down = sorted (r["device] for r in records of r["state"] == "down")

prevent: add a test with unsorted input, since JSON output must be stable

## Fault 3: ci.yml has no checkout in the test job
Symptom: pytest -q fails with "no tests ran" or "file or directory not found: tests". The package  job has a checkout, but test doesn't

Cause: a fresh runner has an empty workspace, and setup-python doesnt fetch your code

Fix: add - uses: actions/checkout@v5 as the first step of test

Prevent: start every job from a workflow template that has a checkout step, and make CI required on pull requests

## Fault 4: compise.yaml ports is a string, not a list 
Syptom: docker compose config or up fails with "services.linkwatch.ports must be a list"

Cause: Compose expects a YAML sequence for ports, and ports: "8811:8811" is a scalar

Fix: Write ports: followed by - "8811:8811" on the nexxt line

Prevent: run docker compose config in CI

## Fault 5: site.yml wrong creates: path
Syptom: the "Start linkwatch" tasks runs on every playbook run, so it isn't idempotent and can start duplicate servers

Cause: the command writes linkwatch.out in {{ app_dir }}, but create: checks /tmp/linkwatch.out, which never exists

Fix: creates: "{{ app_dir }}/linkwatch.out"

Prevent: run the playbook twice and require changed=0 the second time, or use a proper service or process manager 

## Fault 6: Dockerfile LABEL uses $SEED before ARG SEED is declared
Symptom: docker inspect shows the org.bytown.seed as empty, even with --build-arg SEED=11

Cause: an ARG is only available after the line that declares it, and LABEL comes first

Fix: move ARG SEED=11 above the lABEL org.bytown.seed=$SEED line

Prevent: declare all ARG at the top of the Dockerfile, and check the label in CI with docker inspect

## Fault 7: Jenkinsfile: || true on the test stage 
Symptom: the pipeline is green even when tests fail

Cause: || true forces the shell command to exit 0, so Jenkins never sees the pytest failure

Fix: use sh '.venv/bin/python -m pytest -q'

Prevent: never add || true to a test step, and review pipeline changes in pull requests

## Fault 8: Health check with no wait
Symptom: the lask task can fail with "Connections refused" on localhost:8811 right after the start task, even though the server would be up a second later

Cause: the start tasks run nohup python3 server.py &, which returns immediately, and the uri checks runs befire the server is listening

Fix: I added retries, delay and until to check in site.yml, and made failed_when handle a missing response

Prevent: wait for the port ot open (wait_for) or retry health checks, and run the playbook twice in CI
