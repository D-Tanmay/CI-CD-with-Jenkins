hndixit25@gmail.com@pr-vm-test:/$ history
    1  ls -lrt
    2  sudo apt-get kind
    3  sudo apt-get update
    4  sudo apt-get install kind
    5  sudo apt-get install docker.io
    6  docker status
    7  docker
    8  kubectl get pod
    9  df -kh
   10  touch mani.txt
   11  ls -lrt
   12  echo "file-attached" | s-nail -s "attached" -a mani.txt tanmaydixit026@gmail.com
   13  sudo apt install s-nail
   14  echo "file-attached" | s-nail -s "attached" -a mani.txt tanmaydixit026@gmail.com
   15  sudo apt-get install docker-compose -y
   16  docker ps
   17  whoami
   18  sudo usermod -aG docker hndixit25@gmail.com
   19  sudo reboot
   20  docker ps
   21  sudo apt update
   22  sudo apt install fontconfig openjdk-17-jre
   23  java -version
   24  sudo wget -O /usr/share/keyrings/jenkins-keyring.asc https://pkg.jenkins.io/debian-stable/jenkins.io-2023.key
   25  echo "deb [signed-by=/usr/share/keyrings/jenkins-keyring.asc]" https://pkg.jenkins.io/debian-stable binary/ | sudo tee /etc/apt/sources.list.d/jenkins.list > /dev/null
   26  sudo apt-get update
   27  sudo apt-get install jenkins
   28  sudo apt update
   29  sudo apt install -y fontconfig openjdk-17-jre wget gnupg
   30  curl -fsSL https://pkg.jenkins.io/debian-stable/jenkins.io-2023.key | sudo tee /usr/share/keyrings/jenkins-keyring.asc > /dev/null
   31  echo "deb [signed-by=/usr/share/keyrings/jenkins-keyring.asc] https://pkg.jenkins.io/debian-stable binary/" | sudo tee /etc/apt/sources.list.d/jenkins.list > /dev/null
   32  sudo apt update
   33  sudo apt install -y jenkins
   34  cat /etc/apt/sources.list.d/jenkins.list
   35  sudo apt install -y ca-certificates curl
   36  curl -fsSL https://pkg.jenkins.io/debian-stable/jenkins.io-2023.key | sudo gpg --dearmor -o /usr/share/keyrings/jenkins-keyring.asc
   37  sudo rm -f /etc/apt/sources.list.d/jenkins.list
   38  echo "deb [signed-by=/usr/share/keyrings/jenkins-keyring.asc] https://pkg.jenkins.io/debian-stable binary/" | sudo tee /etc/apt/sources.list.d/jenkins.list
   39  sudo apt update
   40  apt-cache policy jenkins
   41  sudo apt install -y jenkins
   42  sudo rm -f /usr/share/keyrings/jenkins-keyring.asc
   43  curl -fsSL https://pkg.jenkins.io/debian-stable/jenkins.io-2023.key | sudo gpg --dearmor -o /usr/share/keyrings/jenkins-keyring.asc
   44  sudo chmod 644 /usr/share/keyrings/jenkins-keyring.asc
   45  sudo apt update
   46  curl -fsSL https://pkg.jenkins.io/debian-stable/jenkins.io-2023.key | sudo tee /usr/share/keyrings/jenkins-keyring.asc > /dev/null
   47  sudo rm /etc/apt/sources.list.d/jenkins.list 2>/dev/null; true
   48  echo "deb [signed-by=/usr/share/keyrings/jenkins-keyring.asc] https://pkg.jenkins.io/debian-stable binary/" | sudo tee /etc/apt/sources.list.d/jenkins.list > /dev/null
   49  sudo apt update
   50  cat /usr/share/keyrings/jenkins-keyring.asc
   51  cat /tmp/jenkins.key | gpg --dearmor | sudo tee /usr/share/keyrings/jenkins-keyring.gpg > /dev/null
   52  cat /usr/share/keyrings/jenkins-keyring.asc | gpg --dearmor | sudo tee /usr/share/keyrings/jenkins-keyring.gpg > /dev/null
   53  gpg --show-keys /usr/share/keyrings/jenkins-keyring.gpg
   54  curl -fsSL https://pkg.jenkins.io/debian-stable/jenkins.io-2025.key -o /tmp/jenkins-2025.key
   55  sudo gpg --keyserver keyserver.ubuntu.com --recv-keys 7198F4B714ABFC68
   56  sudo gpg --export 7198F4B714ABFC68 | sudo tee /usr/share/keyrings/jenkins-keyring.gpg > /dev/null
   57  gpg --show-keys /usr/share/keyrings/jenkins-keyring.gpg
   58  echo "deb [signed-by=/usr/share/keyrings/jenkins-keyring.gpg] https://pkg.jenkins.io/debian-stable binary/" | sudo tee /etc/apt/sources.list.d/jenkins.list > /dev/null
   59  sudo apt update
   60  sudo apt install fontconfig openjdk-21-jre -y
   61  sudo apt install jenkins -y
   62  sudo systemctl enable jenkins
   63  sudo systemctl start jenkins
   64  sudo systemctl status jenkins
   65  sudo systemctl start jenkins
   66  sudo systemctl status jenkins
   67  curl ifconfig.me
   68  cat /var/lib/jenkins/secrets/initialAdminPassword
   69  sudo cat /var/lib/jenkins/secrets/initialAdminPassword
   70  docker run -itd --name sonarqube-server -p 9000:9000 sonarqube:lts-community
   71  docker ps
   72  wget -qO - https://aquasecurity.github.io/trivy-repo/deb/public.key | gpg --dearmor | sudo tee /usr/share/keyrings/trivy.gpg > /dev/null
   73  echo "deb [signed-by=/usr/share/keyrings/trivy.gpg] https://aquasecurity.github.io/trivy-repo/deb generic main" | sudo tee /etc/apt/sources.list.d/trivy.list
   74  sudo apt-get update
   75  sudo apt-get install -y trivy
   76  trivy --version
   77  trivy image redis
   78  vi file.txt
   79  cat file.txt
   80  sudo systemctl status sonarqube
   81  sudo systemctl start sonarqube
   82  curl http://localhost:9000/api/v2/analysis/version
   83  sudo apt update
   84  sudo apt install -y openjdk-17-jdk
   85  java -version   # verify
   86  # Install dependencies
   87  sudo apt update
   88  sudo apt install -y unzip wget
   89  # Create a dedicated user (SonarQube can't run as root)
   90  sudo adduser --system --no-create-home --group --disabled-login sonarqube
   91  # Download SonarQube
   92  wget https://binaries.sonarsource.com/Distribution/sonarqube/sonarqube-10.4.1.88267.zip
   93  sudo unzip sonarqube-10.4.1.88267.zip -d /opt
   94  sudo mv /opt/sonarqube-10.4.1.88267 /opt/sonarqube
   95  # Set ownership
   96  sudo chown -R sonarqube:sonarqube /opt/sonarqube
   97  # Start SonarQube
   98  sudo -u sonarqube /opt/sonarqube/bin/linux-x86-64/sonar.sh start
   99  sudo apt install -y wget apt-transport-https gnupg
  100  # Add Trivy's official repo and GPG key
  101  wget -qO - https://aquasecurity.github.io/trivy-repo/deb/public.key |   gpg --dearmor | sudo tee /usr/share/keyrings/trivy.gpg > /dev/null
  102  echo "deb [signed-by=/usr/share/keyrings/trivy.gpg] \
  https://aquasecurity.github.io/trivy-repo/deb generic main" |   sudo tee /etc/apt/sources.list.d/trivy.list
  103  sudo apt update
  104  sudo apt install -y trivy
  105  trivy --version   # verify
  106  sudo -u sonarqube /opt/sonarqube/bin/linux-x86-64/sonar.sh start
  107  # Wait 60 seconds, then check logs
  108  tail -f /opt/sonarqube/logs/sonar.log
  109  sudo apt-get update
  110  sudp apt-get install docker.io
  111  sudo apt-get install docker.io
  112  sudo apt-get install docker-compose-y
  113  sudo apt-get install docker-compose -y
  114  docker ps
  115  # Update packages
  116  sudo apt update && sudo apt upgrade -y
  117  # Install Java 21
  118  sudo apt install openjdk-21-jdk -y
  119  # Verify installation
  120  java -version
  121  # Set JAVA_HOME environment variable
  122  echo 'JAVA_HOME="/usr/lib/jvm/java-21-openjdk-amd64"' | sudo tee -a /etc/environment
  123  source /etc/environment
  124  echo $JAVA_HOME
  125  sudo apt install postgresql postgresql-contrib -y
  126  # Start and enable PostgreSQL
  127  sudo systemctl start postgresql
  128  sudo systemctl enable postgresql
  129  # Create SonarQube DB user and database
  130  sudo -u postgres psql <<EOF
CREATE USER sonarqube WITH ENCRYPTED PASSWORD 'sonar@123';
CREATE DATABASE sonarqube OWNER sonarqube;
GRANT ALL PRIVILEGES ON DATABASE sonarqube TO sonarqube;
EOF

  131  # Set kernel parameters
  132  sudo tee -a /etc/sysctl.conf <<EOF
vm.max_map_count=524288
fs.file-max=131072
EOF

  133  sudo sysctl -p
  134  # Set ulimits
  135  sudo tee -a /etc/security/limits.conf <<EOF
sonarqube   -   nofile   131072
sonarqube   -   nproc    8192
EOF

  136  # Install unzip
  137  sudo apt install unzip wget -y
  138  # Download SonarQube (latest community edition)
  139  cd /tmp
  140  sudo wget https://binaries.sonarsource.com/Distribution/sonarqube/sonarqube-25.2.0.102705.zip
  141  # Extract and move to /opt
  142  sudo unzip sonarqube-25.2.0.102705.zip -d /opt
  143  sudo mv /opt/sonarqube-25.2.0.102705 /opt/sonarqube
  144  # Create sonarqube user (SonarQube cannot run as root)
  145  sudo groupadd sonar
  146  sudo useradd -c "SonarQube User" -d /opt/sonarqube -g sonar -s /bin/bash sonarqube
  147  sudo chown -R sonarqube:sonar /opt/sonarqube
  148  cd ..
  149  # Add Jenkins GPG key
  150  curl -fsSL https://pkg.origin.jenkins.io/debian-stable/jenkins.io-2026.key |   sudo tee /usr/share/keyrings/jenkins-keyring.asc > /dev/null
  151  # Add Jenkins stable (LTS) repository
  152  echo "deb [signed-by=/usr/share/keyrings/jenkins-keyring.asc] \
  https://pkg.origin.jenkins.io/debian-stable/ binary/" |   sudo tee /etc/apt/sources.list.d/jenkins.list > /dev/null
  153  # Update and install Jenkins
  154  sudo apt update
  155  sudo apt install jenkins -y
  156  sudo systemctl start jenkins
  157  sudo systemctl enable jenkins
  158  sudo systemctl status jenkins
  159  history