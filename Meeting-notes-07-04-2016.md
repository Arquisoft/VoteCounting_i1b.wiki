User stories must be done (using cucumber)

Unitary test with selenium better
Need to configure: 

pom.xml:
selenium version: 2.53.0

travis:
before_script:
  - "export DISPLAY=:99.0"
  - "sh -e /etc/init.d/xvfb start"
  - sleep 3 # give xvfb some time to start
