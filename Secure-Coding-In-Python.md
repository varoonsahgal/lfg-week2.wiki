<html><head></head><body><h1>Secure Coding with Python</h1><h2>Overview</h2><p>Python makes it easy to build applications quickly. It is commonly used for:</p><ul><li><p>Web applications</p></li><li><p>REST APIs</p></li><li><p>AWS Lambda functions</p></li><li><p>Data-processing pipelines</p></li><li><p>Automation scripts</p></li><li><p>Command-line tools</p></li><li><p>Machine learning systems</p></li><li><p>Infrastructure automation</p></li></ul><p>Python’s simplicity can improve productivity, but it can also make insecure shortcuts easy to write.</p><p>For example, Python allows developers to:</p><ul><li><p>Construct SQL queries with strings</p></li><li><p>Execute operating-system commands</p></li><li><p>Dynamically evaluate code</p></li><li><p>Deserialize complex objects</p></li><li><p>Read secrets directly from files</p></li><li><p>Install thousands of third-party packages</p></li></ul><p>These capabilities are useful, but they must be handled carefully.</p><blockquote><p><strong>Central Idea</strong></p><p>Secure Python development is not about avoiding powerful features. It is about controlling where data comes from, what the application trusts, and what the application is allowed to do.</p></blockquote><hr><h1>Learning Objectives</h1><p>By the end of this lesson, you should be able to:</p><ul><li><p>Explain why secure coding matters in Python</p></li><li><p>Describe the purpose of the OWASP Top 10</p></li><li><p>Recognize common insecure Python coding patterns</p></li><li><p>Replace insecure patterns with safer alternatives</p></li><li><p>Explain the difference between validation, authentication, and authorization</p></li><li><p>Protect passwords, secrets, files, database queries, and application logs</p></li><li><p>Identify tools that can help find Python security problems</p></li></ul><hr><h1>1. Why Secure Coding Matters</h1><p>Applications regularly process data they do not control.</p><p>Examples include:</p><ul><li><p>Form fields</p></li><li><p>Query-string parameters</p></li><li><p>JSON request bodies</p></li><li><p>Uploaded files</p></li><li><p>Database records</p></li><li><p>Queue messages</p></li><li><p>API responses</p></li><li><p>Environment variables</p></li><li><p>Command-line arguments</p></li><li><p>AWS Lambda event payloads</p></li></ul><p>This information should not automatically be trusted.</p><p>An attacker may intentionally submit unexpected data, but security failures can also result from:</p><ul><li><p>Accidental misuse</p></li><li><p>Corrupt files</p></li><li><p>Missing fields</p></li><li><p>Unexpected data types</p></li><li><p>Misconfigured environments</p></li><li><p>Vulnerable dependencies</p></li><li><p>Programming mistakes</p></li></ul><p>A Python application can be compromised when it treats untrusted data as:</p><ul><li><p>A database command</p></li><li><p>An operating-system command</p></li><li><p>Executable Python code</p></li><li><p>A trusted file path</p></li><li><p>An authorized resource identifier</p></li><li><p>A safe serialized object</p></li></ul><blockquote><p><strong>Key Takeaway</strong></p><p>Data should remain data. It should not unexpectedly become code, commands, permissions, or file-system instructions.</p></blockquote><hr><h1>2. What Is OWASP?</h1><p>OWASP stands for the <strong>Open Worldwide Application Security Project</strong>.</p><p>OWASP is a nonprofit, community-driven organization that publishes free resources for improving application security.</p><p>Its resources include:</p><ul><li><p>Security awareness guidance</p></li><li><p>Secure coding cheat sheets</p></li><li><p>Testing guides</p></li><li><p>Application security standards</p></li><li><p>Deliberately vulnerable training applications</p></li><li><p>Guidance for APIs, web applications, cloud systems, and other technologies</p></li></ul><p>One of OWASP’s best-known resources is the <strong>OWASP Top 10</strong>.</p><hr><h1>3. What Is the OWASP Top 10?</h1><p>The OWASP Top 10 is a security-awareness document describing major categories of risk affecting web applications.</p><p>Its purpose is to help development teams:</p><ul><li><p>Recognize common security risks</p></li><li><p>Use a shared security vocabulary</p></li><li><p>Improve application design</p></li><li><p>Review code more effectively</p></li><li><p>Prioritize security improvements</p></li><li><p>Connect security concerns to development practices</p></li></ul><p>The current released version is the <strong>OWASP Top 10:2025</strong>. Its categories are:</p><ol><li><p>Broken Access Control</p></li><li><p>Security Misconfiguration</p></li><li><p>Software Supply Chain Failures</p></li><li><p>Cryptographic Failures</p></li><li><p>Injection</p></li><li><p>Insecure Design</p></li><li><p>Authentication Failures</p></li><li><p>Software or Data Integrity Failures</p></li><li><p>Security Logging and Alerting Failures</p></li><li><p>Mishandling of Exceptional Conditions</p></li></ol><p>The OWASP Top 10 is an awareness document, not a complete application-security standard or proof that an application is secure.</p><blockquote><p><strong>Key Takeaway</strong></p><p>The OWASP Top 10 does not describe ten individual bugs. It describes broad categories that may contain many different weaknesses.</p></blockquote><hr><h1>4. Trust Boundaries in a Python Application</h1><p>A trust boundary is a point where data moves from one level of trust to another.</p><p>Consider a Python API:</p><pre><code class="language-text">User
  |
  v
Python Web Application
  |
  +----&gt; Database
  |
  +----&gt; File System
  |
  +----&gt; External API
</code></pre><p>The application receives data from the user and then uses that data to interact with more trusted systems.</p><p>At each boundary, ask:</p><ol><li><p>Where did this value come from?</p></li><li><p>Has it been validated?</p></li><li><p>Is it being used as data or as a command?</p></li><li><p>Is the caller authorized to perform this operation?</p></li><li><p>Could the value expose sensitive information?</p></li><li><p>What happens if the operation fails?</p></li><li><p>What gets written to logs?</p></li></ol><p>In an AWS Lambda function, for example, this value remains untrusted:</p><pre><code class="language-python">user_id = event["queryStringParameters"]["user_id"]
</code></pre><p>API Gateway transported the value to Lambda, but that does not make it safe.</p><hr><h1>5. Validate External Input</h1><p>Input validation verifies that data has the expected:</p><ul><li><p>Type</p></li><li><p>Format</p></li><li><p>Length</p></li><li><p>Range</p></li><li><p>Structure</p></li><li><p>Allowed values</p></li></ul><p>OWASP recommends validating input as early as possible and checking both syntax and expected business meaning.</p><h2>Insecure Example</h2><pre><code class="language-python">def create_user(age):
    return {
        "age": int(age)
    }
</code></pre><p>Problems include:</p><ul><li><p>Negative values are accepted</p></li><li><p>Unrealistic values are accepted</p></li><li><p>Extremely large input is accepted</p></li><li><p>Invalid input produces an uncontrolled exception</p></li></ul><h2>More Secure Example</h2><pre><code class="language-python">def parse_age(value: str) -&gt; int:
    if not isinstance(value, str):
        raise ValueError("Age must be provided as text")

    if not value.isdecimal():
        raise ValueError("Age must contain only digits")

    age = int(value)

    if not 0 &lt;= age &lt;= 130:
        raise ValueError("Age must be between 0 and 130")

    return age
</code></pre><p>This example verifies both the data format and the acceptable range.</p><h2>Use Allowlists Where Practical</h2><p>An allowlist defines what is accepted.</p><pre><code class="language-python">ALLOWED_ACCOUNT_TYPES = {"standard", "premium", "enterprise"}


def validate_account_type(value: str) -&gt; str:
    normalized_value = value.strip().lower()

    if normalized_value not in ALLOWED_ACCOUNT_TYPES:
        raise ValueError("Unsupported account type")

    return normalized_value
</code></pre><p>This is generally safer than trying to create an extensive list of every possible malicious value.</p><blockquote><p><strong>Key Takeaway</strong></p><p>Do not ask only, “Does this value look dangerous?” Ask, “Does this value match exactly what the application expects?”</p></blockquote><hr><h1>6. Prevent SQL Injection</h1><p>SQL injection occurs when untrusted input changes the structure or meaning of a database query.</p><p>This is related to:</p><blockquote><p><strong>OWASP A05: Injection</strong></p></blockquote><h2>Insecure Example</h2><pre><code class="language-python">import sqlite3


def find_user(username: str):
    connection = sqlite3.connect("users.db")

    query = (
        f"SELECT id, username, email "
        f"FROM users WHERE username = '{username}'"
    )

    return connection.execute(query).fetchone()
</code></pre><p>An attacker could supply a value containing SQL syntax.</p><p>For example:</p><pre><code class="language-text">' OR '1'='1
</code></pre><p>The input is no longer treated only as a username. It becomes part of the SQL command.</p><h2>Secure Example</h2><pre><code class="language-python">import sqlite3


def find_user(username: str):
    connection = sqlite3.connect("users.db")

    query = """
        SELECT id, username, email
        FROM users
        WHERE username = ?
    """

    return connection.execute(query, (username,)).fetchone()
</code></pre><p>The placeholder separates the SQL command from the submitted value.</p><p>Python’s <code inline="">sqlite3</code> documentation specifically recommends parameter substitution instead of constructing SQL statements with string operations.</p><h2>Important Detail</h2><p>The comma is required when passing a tuple containing one value:</p><pre><code class="language-python">(username,)
</code></pre><p>This is not the same as:</p><pre><code class="language-python">(username)
</code></pre><h2>Parameterization Does Not Replace Authorization</h2><p>A parameterized query prevents the input from changing the SQL structure. It does not determine whether the caller is allowed to access the returned data.</p><blockquote><p><strong>Key Takeaway</strong></p><p>Parameterization prevents data from becoming SQL code. Authorization determines whether the requested data should be returned.</p></blockquote><hr><h1>7. Avoid Operating-System Command Injection</h1><p>Python can execute operating-system commands using functions such as:</p><ul><li><p><code inline="">os.system()</code></p></li><li><p><code inline="">os.popen()</code></p></li><li><p><code inline="">subprocess.run()</code></p></li><li><p><code inline="">subprocess.Popen()</code></p></li></ul><p>Command injection can occur when untrusted data is inserted into a shell command.</p><p>This is another form of:</p><blockquote><p><strong>OWASP A05: Injection</strong></p></blockquote><h2>Insecure Example</h2><pre><code class="language-python">import os


def check_host(host: str):
    os.system(f"ping -c 1 {host}")
</code></pre><p>An attacker may submit shell operators along with the hostname.</p><p>The resulting value could cause the shell to execute an additional command.</p><h2>Better: Avoid the Operating-System Command</h2><p>The strongest defense is often to use a Python library instead of calling a shell command.</p><pre><code class="language-python">import socket


def resolve_host(host: str) -&gt; str:
    return socket.gethostbyname(host)
</code></pre><p>OWASP recommends avoiding direct operating-system commands when a library or built-in API can perform the required operation.</p><h2>When a Subprocess Is Necessary</h2><p>Validate the input and pass arguments as a list.</p><pre><code class="language-python">import ipaddress
import subprocess


def ping_ip(address: str) -&gt; None:
    validated_address = str(ipaddress.ip_address(address))

    subprocess.run(
        ["/bin/ping", "-c", "1", validated_address],
        shell=False,
        check=True,
        timeout=5,
    )
</code></pre><p>Security improvements include:</p><ul><li><p>The IP address is validated</p></li><li><p>Arguments are passed separately</p></li><li><p><code inline="">shell=True</code> is not used</p></li><li><p>An absolute executable path is used</p></li><li><p>A timeout is configured</p></li><li><p>Failure raises an exception</p></li></ul><h2>Do Not Assume <code inline="">shell=False</code> Solves Everything</h2><p>Even without a shell, input may still affect the called program.</p><p>For example, some programs interpret arguments beginning with <code inline="">-</code> as options.</p><p>The safest order is:</p><ol><li><p>Avoid the external command</p></li><li><p>Validate the input</p></li><li><p>Use an argument list</p></li><li><p>Avoid a shell</p></li><li><p>Run with minimal operating-system permissions</p></li><li><p>Configure a timeout</p></li></ol><blockquote><p><strong>Key Takeaway</strong></p><p>Do not place untrusted input into an operating-system command string.</p></blockquote><hr><h1>8. Do Not Use <code inline="">eval()</code> or <code inline="">exec()</code> with Untrusted Input</h1><p>Python’s <code inline="">eval()</code> function evaluates a string as a Python expression.</p><h2>Insecure Example</h2><pre><code class="language-python">def calculate(expression: str):
    return eval(expression)
</code></pre><p>A caller is not limited to ordinary arithmetic. The input is treated as Python code.</p><p>Python’s official documentation warns that <code inline="">eval()</code> and <code inline="">exec()</code> execute arbitrary code and should not be used with untrusted input.</p><h2>More Secure Example</h2><p>Use an allowlist of supported operations.</p><pre><code class="language-python">import operator


OPERATIONS = {
    "add": operator.add,
    "subtract": operator.sub,
    "multiply": operator.mul,
    "divide": operator.truediv,
}


def calculate(operation: str, left: float, right: float) -&gt; float:
    selected_operation = OPERATIONS.get(operation)

    if selected_operation is None:
        raise ValueError("Unsupported operation")

    if operation == "divide" and right == 0:
        raise ValueError("Cannot divide by zero")

    return selected_operation(left, right)
</code></pre><p>Instead of executing arbitrary code, the application chooses from known operations.</p><h2>What About <code inline="">ast.literal_eval()</code>?</h2><p><code inline="">ast.literal_eval()</code> can parse Python literal structures such as:</p><ul><li><p>Strings</p></li><li><p>Numbers</p></li><li><p>Lists</p></li><li><p>Dictionaries</p></li><li><p>Tuples</p></li><li><p>Boolean values</p></li><li><p><code inline="">None</code></p></li></ul><p>It does not execute general Python expressions, but input size and complexity should still be limited.</p><p>For data interchange, JSON is often clearer:</p><pre><code class="language-python">import json


def parse_settings(value: str) -&gt; dict:
    settings = json.loads(value)

    if not isinstance(settings, dict):
        raise ValueError("Settings must be a JSON object")

    return settings
</code></pre><blockquote><p><strong>Key Takeaway</strong></p><p>Do not solve a data-parsing problem by turning the data into executable Python code.</p></blockquote><hr><h1>9. Avoid Unsafe Deserialization</h1><p>Serialization converts an object into a format that can be stored or transmitted.</p><p>Deserialization reconstructs the object.</p><p>Python’s <code inline="">pickle</code> module can serialize complex Python objects, but it can also cause code to run while data is being deserialized.</p><h2>Insecure Example</h2><pre><code class="language-python">import pickle


def load_session(request_body: bytes):
    return pickle.loads(request_body)
</code></pre><p>If the data came from a user, uploaded file, queue, cache, or untrusted system, it may be malicious.</p><p>Python’s official documentation states that <code inline="">pickle</code> is not secure and that malicious pickle data can execute arbitrary code during unpickling.</p><h2>More Secure Example</h2><p>Use a simpler data format and validate its structure.</p><pre><code class="language-python">import json
from typing import Any


def load_session(request_body: bytes) -&gt; dict[str, Any]:
    data = json.loads(request_body.decode("utf-8"))

    if not isinstance(data, dict):
        raise ValueError("Session data must be an object")

    allowed_fields = {"user_id", "expires_at"}

    if set(data) - allowed_fields:
        raise ValueError("Unexpected session fields")

    if not isinstance(data.get("user_id"), int):
        raise ValueError("user_id must be an integer")

    if not isinstance(data.get("expires_at"), str):
        raise ValueError("expires_at must be a string")

    return data
</code></pre><p>JSON does not execute Python objects, but JSON data must still be treated as untrusted.</p><h2>YAML Example</h2><p>Unsafe PyYAML usage:</p><pre><code class="language-python">import yaml

data = yaml.load(document, Loader=yaml.Loader)
</code></pre><p>Safer for untrusted configuration data:</p><pre><code class="language-python">import yaml

data = yaml.safe_load(document)
</code></pre><p><code inline="">safe_load()</code> limits construction to simpler data types instead of arbitrary Python objects.</p><blockquote><p><strong>Key Takeaway</strong></p><p>Never deserialize an untrusted object format merely because the file extension or source appears familiar.</p></blockquote><hr><h1>10. Authentication Is Not Authorization</h1><p>Authentication asks:</p><blockquote><p>Who is the caller?</p></blockquote><p>Authorization asks:</p><blockquote><p>What is the caller permitted to do?</p></blockquote><p>A user can be correctly authenticated but still access data they do not own.</p><p>This relates directly to:</p><blockquote><p><strong>OWASP A01: Broken Access Control</strong></p></blockquote><h2>Insecure Example</h2><pre><code class="language-python">def get_order(order_id: int):
    return order_repository.find_by_id(order_id)
</code></pre><p>The function returns the requested order without checking who requested it.</p><p>A caller may change:</p><pre><code class="language-text">/orders/1001
</code></pre><p>to:</p><pre><code class="language-text">/orders/1002
</code></pre><h2>More Secure Example</h2><pre><code class="language-python">class OrderNotFoundError(Exception):
    pass


def get_order(order_id: int, current_user):
    order = order_repository.find_by_id(order_id)

    if order is None:
        raise OrderNotFoundError()

    owns_order = order.customer_id == current_user.customer_id
    has_admin_access = current_user.is_admin

    if not owns_order and not has_admin_access:
        # A generic not-found response can avoid revealing
        # that another customer's order exists.
        raise OrderNotFoundError()

    return order
</code></pre><p>Authorization is enforced using both the requested resource and the authenticated user.</p><h2>Do Not Trust a User ID Submitted by the Client</h2><p>Insecure:</p><pre><code class="language-python">requested_customer_id = request.json["customer_id"]
</code></pre><p>Better:</p><pre><code class="language-python">requested_customer_id = current_user.customer_id
</code></pre><p>Where possible, derive identity-related values from a verified token or server-side session rather than trusting the client to provide them.</p><h2>AWS Connection</h2><p>A valid token accepted by Amazon API Gateway proves that a token passed validation.</p><p>It does not automatically prove that the caller may access every customer, document, order, or database row.</p><p>Similarly, a Lambda IAM execution role controls what the Lambda function may do in AWS. It does not replace authorization checks inside the Python application.</p><blockquote><p><strong>Key Takeaway</strong></p><p>Enforce authorization on every protected request and every protected resource.</p></blockquote><hr><h1>11. Do Not Hard-Code Secrets</h1><p>Secrets include:</p><ul><li><p>Database passwords</p></li><li><p>API keys</p></li><li><p>Signing keys</p></li><li><p>Encryption keys</p></li><li><p>Service credentials</p></li><li><p>AWS access keys</p></li></ul><h2>Insecure Example</h2><pre><code class="language-python">DATABASE_PASSWORD = "ProductionPassword123!"
API_KEY = "abcd-1234-secret"
</code></pre><p>Hard-coded secrets may appear in:</p><ul><li><p>Git history</p></li><li><p>Code reviews</p></li><li><p>Build artifacts</p></li><li><p>Logs</p></li><li><p>Deployment packages</p></li><li><p>Shared code samples</p></li><li><p>Container images</p></li></ul><h2>Better Example</h2><pre><code class="language-python">import os


def load_database_password() -&gt; str:
    password = os.environ.get("DATABASE_PASSWORD")

    if not password:
        raise RuntimeError("DATABASE_PASSWORD is not configured")

    return password
</code></pre><p>Environment variables separate configuration from source code, although the deployment environment must still protect them.</p><h2>AWS Example</h2><p>A Python application running in AWS can retrieve a secret from AWS Secrets Manager.</p><pre><code class="language-python">import json

import boto3


def load_database_credentials(secret_id: str) -&gt; dict:
    client = boto3.client("secretsmanager")

    response = client.get_secret_value(SecretId=secret_id)
    secret = json.loads(response["SecretString"])

    required_fields = {"username", "password", "host"}

    if not required_fields.issubset(secret):
        raise RuntimeError("Database secret is incomplete")

    return secret
</code></pre><p>The Lambda, EC2 instance, or ECS task should use an IAM role that grants access only to the required secret.</p><h2>Do Not Store AWS Keys When a Role Can Be Used</h2><p>Avoid:</p><pre><code class="language-python">import boto3

client = boto3.client(
    "s3",
    aws_access_key_id="AKIA...",
    aws_secret_access_key="secret...",
)
</code></pre><p>Prefer:</p><pre><code class="language-python">import boto3

client = boto3.client("s3")
</code></pre><p>The AWS SDK can obtain temporary credentials from the workload’s assigned IAM role.</p><p>OWASP recommends centralizing secret storage, access control, auditing, and rotation.</p><blockquote><p><strong>Key Takeaway</strong></p><p>Source code should refer to a secret, not contain the secret.</p></blockquote><hr><h1>12. Generate Security Tokens with <code inline="">secrets</code></h1><p>Python’s <code inline="">random</code> module is designed for simulation and general-purpose randomness. It should not be used to create security tokens.</p><h2>Insecure Example</h2><pre><code class="language-python">import random


def generate_reset_code() -&gt; str:
    return str(random.randint(100000, 999999))
</code></pre><p>Values generated this way may be predictable.</p><h2>More Secure Example</h2><pre><code class="language-python">import secrets


def generate_reset_token() -&gt; str:
    return secrets.token_urlsafe(32)
</code></pre><p>Python’s <code inline="">secrets</code> module is specifically designed for security-sensitive values such as password-reset tokens and hard-to-guess URLs.</p><p>Other useful functions include:</p><pre><code class="language-python">import secrets

hex_token = secrets.token_hex(32)
binary_token = secrets.token_bytes(32)
numeric_code = str(secrets.randbelow(1_000_000)).zfill(6)
</code></pre><p>A numeric code may still require:</p><ul><li><p>A short expiration time</p></li><li><p>Attempt limits</p></li><li><p>Rate limiting</p></li><li><p>Single-use enforcement</p></li><li><p>Secure storage</p></li></ul><blockquote><p><strong>Key Takeaway</strong></p><p>Use <code inline="">secrets</code>, not <code inline="">random</code>, for credentials, reset links, session identifiers, and security codes.</p></blockquote><hr><h1>13. Store Passwords Securely</h1><p>Passwords should not be:</p><ul><li><p>Stored in plaintext</p></li><li><p>Encrypted with a reversible encryption key</p></li><li><p>Hashed with a fast general-purpose hash alone</p></li><li><p>Stored with the same unsalted hash</p></li></ul><h2>Insecure Example</h2><pre><code class="language-python">import hashlib


def hash_password(password: str) -&gt; str:
    return hashlib.sha256(password.encode("utf-8")).hexdigest()
</code></pre><p>SHA-256 is intentionally fast. Attackers can test large numbers of password guesses quickly.</p><h2>More Secure Example with Argon2</h2><p>Install the library:</p><pre><code class="language-bash">python -m pip install argon2-cffi
</code></pre><p>Hash a password:</p><pre><code class="language-python">from argon2 import PasswordHasher


password_hasher = PasswordHasher()


def hash_password(password: str) -&gt; str:
    return password_hasher.hash(password)
</code></pre><p>Verify a password:</p><pre><code class="language-python">from argon2 import PasswordHasher
from argon2.exceptions import VerifyMismatchError


password_hasher = PasswordHasher()


def verify_password(stored_hash: str, supplied_password: str) -&gt; bool:
    try:
        password_hasher.verify(stored_hash, supplied_password)
        return True
    except VerifyMismatchError:
        return False
</code></pre><p>OWASP recommends Argon2id as the preferred password-hashing algorithm when it is available.</p><p>In many applications, authentication is handled by:</p><ul><li><p>A trusted identity provider</p></li><li><p>A framework authentication package</p></li><li><p>Amazon Cognito</p></li><li><p>An enterprise identity system</p></li></ul><p>This can reduce the need to implement password storage directly.</p><blockquote><p><strong>Key Takeaway</strong></p><p>Password hashing is a specialized security task. Use a well-established password-hashing library rather than inventing an algorithm.</p></blockquote><hr><h1>14. Compare Security Values Safely</h1><p>Applications may compare:</p><ul><li><p>Webhook signatures</p></li><li><p>Message authentication codes</p></li><li><p>Verification tokens</p></li><li><p>Signed request values</p></li></ul><h2>Less Secure Example</h2><pre><code class="language-python">def signatures_match(expected: str, received: str) -&gt; bool:
    return expected == received
</code></pre><p>Ordinary comparisons may stop when the first difference is found. In some environments, measurable timing differences can reveal information.</p><h2>More Secure Example</h2><pre><code class="language-python">import hmac


def signatures_match(expected: str, received: str) -&gt; bool:
    return hmac.compare_digest(expected, received)
</code></pre><p>Python recommends <code inline="">compare_digest()</code> when verifying externally supplied digests to reduce exposure to timing attacks.</p><blockquote><p><strong>Key Takeaway</strong></p><p>Use purpose-built security APIs instead of treating security values like ordinary strings.</p></blockquote><hr><h1>15. Prevent Path Traversal</h1><p>Path traversal occurs when user input causes an application to access a file outside an intended directory.</p><p>This may relate to:</p><ul><li><p>Broken access control</p></li><li><p>Injection</p></li><li><p>Security misconfiguration</p></li></ul><h2>Insecure Example</h2><pre><code class="language-python">from pathlib import Path


def read_report(filename: str) -&gt; str:
    path = Path("/srv/reports") / filename
    return path.read_text()
</code></pre><p>A caller may submit:</p><pre><code class="language-text">../../etc/passwd
</code></pre><h2>More Secure Example</h2><pre><code class="language-python">from pathlib import Path


REPORT_DIRECTORY = Path("/srv/reports").resolve()


def read_report(filename: str) -&gt; str:
    candidate = (REPORT_DIRECTORY / filename).resolve()

    try:
        candidate.relative_to(REPORT_DIRECTORY)
    except ValueError as error:
        raise ValueError("Invalid report path") from error

    if not candidate.is_file():
        raise FileNotFoundError("Report not found")

    return candidate.read_text(encoding="utf-8")
</code></pre><p>The code:</p><ol><li><p>Builds the requested path</p></li><li><p>Resolves parent-directory references</p></li><li><p>Verifies that the result remains inside the allowed directory</p></li><li><p>Verifies that it is a file</p></li></ol><h2>Even Better: Do Not Accept File Paths</h2><p>Instead of accepting an arbitrary filename, accept an identifier.</p><pre><code class="language-python">REPORTS = {
    "monthly-sales": Path("/srv/reports/monthly-sales.pdf"),
    "inventory": Path("/srv/reports/inventory.pdf"),
}


def get_report_path(report_id: str) -&gt; Path:
    path = REPORTS.get(report_id)

    if path is None:
        raise FileNotFoundError("Report not found")

    return path
</code></pre><blockquote><p><strong>Key Takeaway</strong></p><p>An application should control file locations. Users should select resources, not construct server paths.</p></blockquote><hr><h1>16. Prevent Cross-Site Scripting</h1><p>Cross-site scripting, or XSS, occurs when untrusted content is inserted into a web page and interpreted as executable browser content.</p><p>This is commonly treated as an injection risk.</p><h2>Insecure Flask Example</h2><pre><code class="language-python">from flask import Flask, request


app = Flask(__name__)


@app.get("/hello")
def hello():
    name = request.args.get("name", "")
    return f"&lt;h1&gt;Hello, {name}&lt;/h1&gt;"
</code></pre><p>A user may provide HTML or JavaScript as the name.</p><h2>More Secure Flask Example</h2><pre><code class="language-python">from flask import Flask, render_template, request


app = Flask(__name__)


@app.get("/hello")
def hello():
    name = request.args.get("name", "")
    return render_template("hello.html", name=name)
</code></pre><p>Template:</p><pre><code class="language-html">&lt;h1&gt;Hello, {{ name }}&lt;/h1&gt;
</code></pre><p>Modern template engines commonly provide automatic escaping for normal HTML output, but developers can bypass that protection by using unsafe features. OWASP recommends context-appropriate output encoding and framework-provided escaping.</p><p>Avoid disabling escaping for untrusted values:</p><pre><code class="language-html">&lt;!-- Dangerous when name is untrusted --&gt;
&lt;h1&gt;Hello, {{ name | safe }}&lt;/h1&gt;
</code></pre><h2>Validation and Escaping Solve Different Problems</h2><p>Validation asks:</p><blockquote><p>Is this value acceptable for the application?</p></blockquote><p>Escaping asks:</p><blockquote><p>How should this value be safely represented in this output context?</p></blockquote><p>A value may pass validation and still require output encoding.</p><blockquote><p><strong>Key Takeaway</strong></p><p>Validate input when it enters the application and safely encode it when it is placed into HTML, JavaScript, CSS, URLs, or another output format.</p></blockquote><hr><h1>17. Handle Errors Securely</h1><p>Errors can expose:</p><ul><li><p>Internal file paths</p></li><li><p>Database information</p></li><li><p>Credentials</p></li><li><p>Source-code details</p></li><li><p>Dependency versions</p></li><li><p>Stack traces</p></li><li><p>Internal service names</p></li></ul><p>This relates to:</p><blockquote><p><strong>OWASP A10: Mishandling of Exceptional Conditions</strong></p></blockquote><h2>Insecure Example</h2><pre><code class="language-python">def get_customer(customer_id: int):
    try:
        return database.load_customer(customer_id)
    except Exception as error:
        return {
            "error": str(error)
        }
</code></pre><p>The error text may reveal sensitive internal details.</p><h2>More Secure Example</h2><pre><code class="language-python">import logging
import uuid


logger = logging.getLogger(__name__)


def get_customer(customer_id: int):
    request_id = str(uuid.uuid4())

    try:
        customer = database.load_customer(customer_id)

        if customer is None:
            return {
                "message": "Customer not found",
                "request_id": request_id,
            }, 404

        return customer, 200

    except DatabaseUnavailableError:
        logger.exception(
            "Customer lookup failed",
            extra={
                "request_id": request_id,
                "customer_id": customer_id,
            },
        )

        return {
            "message": "Unable to process the request",
            "request_id": request_id,
        }, 500
</code></pre><p>The external response contains:</p><ul><li><p>A generic message</p></li><li><p>A request identifier</p></li><li><p>No internal stack trace</p></li></ul><p>The internal log contains information needed for investigation.</p><h2>Catch Specific Exceptions</h2><p>Avoid:</p><pre><code class="language-python">try:
    perform_payment()
except Exception:
    pass
</code></pre><p>Problems include:</p><ul><li><p>The failure is hidden</p></li><li><p>The application may continue in an invalid state</p></li><li><p>Security events may never be recorded</p></li><li><p>A transaction may be partially completed</p></li></ul><p>Prefer:</p><pre><code class="language-python">try:
    perform_payment()
except PaymentDeclinedError:
    mark_payment_declined()
except PaymentProviderUnavailableError:
    queue_payment_retry()
    raise
</code></pre><blockquote><p><strong>Key Takeaway</strong></p><p>Fail deliberately. Do not expose internal details, silently ignore errors, or continue in an unknown security state.</p></blockquote><hr><h1>18. Log Security Events Without Logging Secrets</h1><p>Security logging can help detect:</p><ul><li><p>Repeated login failures</p></li><li><p>Unauthorized access attempts</p></li><li><p>Input-validation failures</p></li><li><p>Administrative changes</p></li><li><p>Unexpected exceptions</p></li><li><p>Suspicious file access</p></li><li><p>Abnormally high request rates</p></li></ul><p>OWASP recommends purposeful application-security logging while protecting sensitive data from exposure in log files.</p><h2>Insecure Example</h2><pre><code class="language-python">logger.info(
    "Login attempt username=%s password=%s token=%s",
    username,
    password,
    access_token,
)
</code></pre><p>The log now contains credentials.</p><h2>More Secure Example</h2><pre><code class="language-python">logger.warning(
    "Login failed",
    extra={
        "username": username,
        "source_ip": source_ip,
        "request_id": request_id,
    },
)
</code></pre><p>Do not normally log:</p><ul><li><p>Passwords</p></li><li><p>Session cookies</p></li><li><p>Access tokens</p></li><li><p>Secret keys</p></li><li><p>Full authorization headers</p></li><li><p>Database connection strings</p></li><li><p>Complete credit-card numbers</p></li><li><p>Sensitive request bodies</p></li><li><p>Personal information that is not required</p></li></ul><h2>Be Careful with Object Logging</h2><p>This may expose more information than expected:</p><pre><code class="language-python">logger.info("Request: %r", request)
</code></pre><p>Prefer selecting specific fields:</p><pre><code class="language-python">logger.info(
    "Request received",
    extra={
        "method": request.method,
        "path": request.path,
        "request_id": request_id,
    },
)
</code></pre><h2>AWS Connection</h2><p>Python applications running in Lambda, ECS, or EC2 may send logs to CloudWatch Logs.</p><p>A managed log destination does not make the content safe. Secrets written by Python code can still appear in CloudWatch.</p><blockquote><p><strong>Key Takeaway</strong></p><p>Logs should help investigate an incident without creating another data breach.</p></blockquote><hr><h1>19. Use Secure Configuration</h1><p>An application can contain secure code and still be deployed insecurely.</p><p>This relates directly to:</p><blockquote><p><strong>OWASP A02: Security Misconfiguration</strong></p></blockquote><h2>Insecure Flask Configuration</h2><pre><code class="language-python">app.run(
    host="0.0.0.0",
    port=5000,
    debug=True,
)
</code></pre><p>Debug mode may expose internal application information and should not be enabled in production.</p><h2>Better Configuration</h2><pre><code class="language-python">import os


environment = os.environ.get("APP_ENV", "development")

if environment == "production":
    debug_enabled = False
else:
    debug_enabled = True

app.run(
    host="127.0.0.1",
    port=5000,
    debug=debug_enabled,
)
</code></pre><p>In a real production environment, a production web server and deployment platform would normally run the application rather than calling Flask’s development server directly.</p><h2>Other Configuration Risks</h2><p>Examples include:</p><ul><li><p>Default passwords</p></li><li><p>Broad CORS rules</p></li><li><p>Disabled certificate verification</p></li><li><p>Unrestricted file uploads</p></li><li><p>Missing request-size limits</p></li><li><p>Verbose errors</p></li><li><p>Publicly accessible databases</p></li><li><p>Overly permissive IAM roles</p></li><li><p>Unprotected administrative endpoints</p></li></ul><h2>Dangerous TLS Shortcut</h2><p>Avoid:</p><pre><code class="language-python">import requests

response = requests.get(
    "https://api.example.com/data",
    verify=False,
)
</code></pre><p>Prefer certificate verification and a timeout:</p><pre><code class="language-python">import requests

response = requests.get(
    "https://api.example.com/data",
    timeout=10,
)

response.raise_for_status()
</code></pre><blockquote><p><strong>Key Takeaway</strong></p><p>A temporary development shortcut can become a production vulnerability when configuration is copied forward.</p></blockquote><hr><h1>20. Protect the Python Software Supply Chain</h1><p>Most Python applications depend on code from external packages.</p><p>Examples include:</p><ul><li><p>Web frameworks</p></li><li><p>AWS SDKs</p></li><li><p>Database drivers</p></li><li><p>Authentication libraries</p></li><li><p>Data-processing libraries</p></li><li><p>Machine learning libraries</p></li><li><p>Testing tools</p></li></ul><p>This relates to:</p><blockquote><p><strong>OWASP A03: Software Supply Chain Failures</strong></p></blockquote><p>Risks include:</p><ul><li><p>Known vulnerable package versions</p></li><li><p>Malicious packages</p></li><li><p>Typo-squatted package names</p></li><li><p>Compromised maintainers</p></li><li><p>Unreviewed installation scripts</p></li><li><p>Dependencies installed from untrusted repositories</p></li><li><p>Unpinned or unexpectedly changing versions</p></li></ul><h2>Record Dependencies</h2><p>Example <code inline="">requirements.txt</code>:</p><pre><code class="language-text">Flask==3.1.2
requests==2.32.5
boto3==1.40.0
</code></pre><p>Exact versions improve repeatability, although versions must still be reviewed and updated when security fixes are released.</p><h2>Review Package Names Carefully</h2><p>A package with a familiar-looking name is not necessarily the official package.</p><p>Before adding a dependency, consider:</p><ul><li><p>Who maintains it?</p></li><li><p>Is the project actively maintained?</p></li><li><p>Is the repository legitimate?</p></li><li><p>How widely is it used?</p></li><li><p>When was it last updated?</p></li><li><p>Does the project publish security guidance?</p></li><li><p>Does the package require more capability than the application needs?</p></li></ul><h2>Audit Known Vulnerabilities</h2><p>Install <code inline="">pip-audit</code>:</p><pre><code class="language-bash">python -m pip install pip-audit
</code></pre><p>Audit the current environment:</p><pre><code class="language-bash">python -m pip_audit
</code></pre><p>Audit a requirements file:</p><pre><code class="language-bash">python -m pip_audit -r requirements.txt
</code></pre><p><code inline="">pip-audit</code> checks Python environments and dependency specifications for packages with publicly known vulnerabilities.</p><blockquote><p><strong>Key Takeaway</strong></p><p>Your Python application includes the code you wrote and every package that code depends on.</p></blockquote><hr><h1>21. Scan Python Code with Bandit</h1><p>Bandit is a static-analysis tool designed to identify common security issues in Python source code. It examines Python’s abstract syntax tree and applies security checks.</p><p>Install Bandit:</p><pre><code class="language-bash">python -m pip install bandit
</code></pre><p>Scan a project:</p><pre><code class="language-bash">bandit -r .
</code></pre><p>Possible findings include:</p><ul><li><p>Use of <code inline="">eval()</code></p></li><li><p>Hard-coded passwords</p></li><li><p>Unsafe YAML loading</p></li><li><p>Risky subprocess usage</p></li><li><p>Weak cryptographic functions</p></li><li><p>Insecure temporary-file patterns</p></li><li><p>Disabled TLS verification</p></li></ul><p>Example CI job:</p><pre><code class="language-yaml">security-scan:
  stage: test
  image: python:3.12-slim
  before_script:
    - python -m pip install bandit pip-audit
    - python -m pip install -r requirements.txt
  script:
    - bandit -r .
    - python -m pip_audit
</code></pre><p>Security scanners are useful, but they cannot prove that an application is secure.</p><p>For example, a scanner may not understand that:</p><pre><code class="language-python">return order_repository.find_by_id(order_id)
</code></pre><p>allows one customer to retrieve another customer’s order.</p><p>That requires understanding the application’s business rules.</p><blockquote><p><strong>Key Takeaway</strong></p><p>Security tools find patterns. Developers must still reason about authorization, workflows, trust boundaries, and business logic.</p></blockquote><hr><h1>22. Insecure and Secure Python Patterns</h1>
Risk | Insecure pattern | Safer pattern | Related OWASP category
-- | -- | -- | --
SQL injection | SQL built with f-strings | Parameterized queries | Injection
Command injection | os.system() with user input | Python API or validated argument list | Injection
Code execution | eval(user_input) | Explicit parser or operation allowlist | Injection
Unsafe deserialization | pickle.loads() on external data | JSON plus schema validation | Software or Data Integrity Failures
Broken access control | Load resource using only submitted ID | Check resource ownership or role | Broken Access Control
Hard-coded secrets | Password in source code | Secret manager or protected configuration | Security Misconfiguration
Predictable tokens | random.randint() | secrets.token_urlsafe() | Authentication Failures
Weak password storage | Plain SHA-256 | Argon2id password hashing | Cryptographic Failures
Path traversal | Join a user-provided filename | Resolve and constrain paths | Broken Access Control
XSS | Build HTML with an f-string | Escaping template engine | Injection
Information exposure | Return str(exception) | Generic response and protected internal log | Mishandling of Exceptional Conditions
Sensitive logging | Log passwords or tokens | Log identifiers and outcomes | Security Logging and Alerting Failures
Vulnerable packages | Install without review | Pin, audit, and update dependencies | Software Supply Chain Failures
Debug exposure | Production debug mode | Environment-specific secure configuration | Security Misconfiguration

<hr><h1>23. Secure Python Development Checklist</h1><h2>Input</h2><ul><li><p>Is all external input treated as untrusted?</p></li><li><p>Are type, length, range, and format validated?</p></li><li><p>Are unexpected fields rejected?</p></li><li><p>Are request and upload sizes limited?</p></li><li><p>Are allowlists used where practical?</p></li></ul><h2>Databases</h2><ul><li><p>Are queries parameterized?</p></li><li><p>Are database accounts limited to required privileges?</p></li><li><p>Does the application verify authorization before returning records?</p></li><li><p>Are database errors hidden from external users?</p></li></ul><h2>Commands and Dynamic Code</h2><ul><li><p>Can an operating-system command be replaced with a Python API?</p></li><li><p>Is <code inline="">shell=True</code> avoided?</p></li><li><p>Are subprocess arguments passed as a list?</p></li><li><p>Are subprocesses given timeouts?</p></li><li><p>Are <code inline="">eval()</code> and <code inline="">exec()</code> avoided?</p></li><li><p>Is untrusted pickle data prohibited?</p></li></ul><h2>Authentication and Authorization</h2><ul><li><p>Is the caller’s identity verified?</p></li><li><p>Is authorization checked separately?</p></li><li><p>Is ownership checked for each requested resource?</p></li><li><p>Are administrative operations explicitly protected?</p></li><li><p>Does the server derive identity from a verified session or token?</p></li></ul><h2>Secrets and Cryptography</h2><ul><li><p>Are secrets kept out of source code?</p></li><li><p>Are IAM roles used instead of stored AWS keys?</p></li><li><p>Are security tokens created with <code inline="">secrets</code>?</p></li><li><p>Are passwords stored with an established password-hashing algorithm?</p></li><li><p>Are signatures compared with <code inline="">hmac.compare_digest()</code>?</p></li><li><p>Is TLS certificate verification enabled?</p></li></ul><h2>Files</h2><ul><li><p>Are user-controlled paths restricted?</p></li><li><p>Are file types, names, and sizes validated?</p></li><li><p>Are uploaded files stored outside executable directories?</p></li><li><p>Are generated temporary files created securely?</p></li><li><p>Can a user access another user’s file?</p></li></ul><h2>Logging and Errors</h2><ul><li><p>Are important security events logged?</p></li><li><p>Are passwords, tokens, and keys excluded?</p></li><li><p>Are specific exceptions handled?</p></li><li><p>Are generic error messages returned externally?</p></li><li><p>Are request IDs included for troubleshooting?</p></li><li><p>Are failures visible to monitoring systems?</p></li></ul><h2>Dependencies</h2><ul><li><p>Are package names reviewed before installation?</p></li><li><p>Are dependencies recorded?</p></li><li><p>Are known vulnerabilities audited?</p></li><li><p>Are unused dependencies removed?</p></li><li><p>Are security updates applied?</p></li><li><p>Are Bandit and dependency audits included in CI/CD?</p></li></ul><h2>Configuration</h2><ul><li><p>Is debug mode disabled in production?</p></li><li><p>Are secure defaults used?</p></li><li><p>Are permissions minimal?</p></li><li><p>Are timeouts configured?</p></li><li><p>Are public endpoints intentionally exposed?</p></li><li><p>Are production and development configurations separated?</p></li></ul><hr><h1>24. Practice Activity: Identify the Risks</h1><p>Review this function:</p><pre><code class="language-python">import os
import pickle
import random
import sqlite3


DATABASE_PASSWORD = "admin123"


def process_request(username, filename, calculation):
    connection = sqlite3.connect("users.db")

    user = connection.execute(
        f"SELECT * FROM users WHERE username = '{username}'"
    ).fetchone()

    file_contents = open("/srv/uploads/" + filename).read()

    result = eval(calculation)

    token = random.randint(1000, 9999)

    os.system(f"echo {username}")

    session = pickle.loads(file_contents.encode())

    return {
        "user": user,
        "result": result,
        "token": token,
        "session": session,
        "password": DATABASE_PASSWORD,
    }
</code></pre><h2>Risks to Identify</h2><p>The function contains examples of:</p><ol><li><p>A hard-coded secret</p></li><li><p>SQL injection</p></li><li><p>Path traversal</p></li><li><p>Dynamic code execution</p></li><li><p>Predictable token generation</p></li><li><p>Command injection</p></li><li><p>Unsafe deserialization</p></li><li><p>Sensitive information disclosure</p></li><li><p>Missing authorization</p></li><li><p>Missing input validation</p></li><li><p>Unsafe error handling</p></li><li><p>Excessive data returned to the caller</p></li></ol><h2>Discussion Question</h2><p>Which issue would you fix first?</p><p>There is no universal answer. Consider:</p><ul><li><p>How easily can it be exploited?</p></li><li><p>Is the function exposed to external users?</p></li><li><p>What data or systems could be compromised?</p></li><li><p>What permissions does the Python process have?</p></li><li><p>Can the attack lead to code execution?</p></li><li><p>Can the attack affect other users?</p></li><li><p>Are there existing defensive controls?</p></li></ul><hr><h1>25. Final Key Takeaways</h1><blockquote><p><strong>Key Takeaway 1</strong></p><p>Treat every external value as untrusted until its type, format, range, and purpose have been verified.</p></blockquote><blockquote><p><strong>Key Takeaway 2</strong></p><p>Keep data separate from code and commands. Use parameterized queries, safe APIs, explicit parsers, and argument lists.</p></blockquote><blockquote><p><strong>Key Takeaway 3</strong></p><p>Authentication verifies identity. Authorization determines whether that identity may perform a specific action on a specific resource.</p></blockquote><blockquote><p><strong>Key Takeaway 4</strong></p><p>Do not use <code inline="">eval()</code>, <code inline="">exec()</code>, pickle deserialization, or shell commands with untrusted input.</p></blockquote><blockquote><p><strong>Key Takeaway 5</strong></p><p>Use specialized security APIs: <code inline="">secrets</code> for tokens, Argon2id for passwords, and <code inline="">compare_digest()</code> for security comparisons.</p></blockquote><blockquote><p><strong>Key Takeaway 6</strong></p><p>Keep secrets outside source code and use workload identities or IAM roles whenever possible.</p></blockquote><blockquote><p><strong>Key Takeaway 7</strong></p><p>Return limited error information to users while preserving useful diagnostic information in protected logs.</p></blockquote><blockquote><p><strong>Key Takeaway 8</strong></p><p>Dependencies are part of the application. Record, review, scan, and update them.</p></blockquote><blockquote><p><strong>Key Takeaway 9</strong></p><p>Bandit and <code inline="">pip-audit</code> can identify known patterns and vulnerabilities, but tools cannot fully understand application authorization and business logic.</p></blockquote><blockquote><p><strong>Key Takeaway 10</strong></p><p>The OWASP Top 10 provides a framework for understanding risk. Secure Python coding turns that framework into concrete development practices.</p></blockquote><hr><h1>Reflection Questions</h1><ol><li><p>Why is an API request value still untrusted after it reaches a Python application?</p></li><li><p>How does a parameterized query prevent SQL injection?</p></li><li><p>Why is <code inline="">shell=False</code> preferable when starting a subprocess?</p></li><li><p>Why is input validation still necessary when <code inline="">shell=False</code> is used?</p></li><li><p>What makes <code inline="">eval()</code> dangerous?</p></li><li><p>Why should pickle data never be accepted from an untrusted source?</p></li><li><p>What is the difference between authentication and authorization?</p></li><li><p>Why should a user ID generally come from a verified session rather than a request body?</p></li><li><p>Why is the <code inline="">random</code> module inappropriate for password-reset tokens?</p></li><li><p>Why is ordinary SHA-256 not sufficient for password storage?</p></li><li><p>How can path traversal allow access to files outside an upload directory?</p></li><li><p>Why should detailed exceptions be logged rather than returned to users?</p></li><li><p>How could CloudWatch Logs accidentally become a source of credential exposure?</p></li><li><p>What types of problems can Bandit detect?</p></li><li><p>What types of security problems require human understanding of the application?</p></li><li><p>How does dependency scanning relate to the OWASP software-supply-chain category?</p></li><li><p>Which secure coding practices reduce the damage if the application itself is compromised?</p></li><li><p>Why does passing an OWASP Top 10 scan not prove that an application is secure?</p></li></ol><hr><h1>Closing Thought</h1><p>Secure Python development requires repeatedly asking:</p><ul><li><p>Where did this value come from?</p></li><li><p>Why should I trust it?</p></li><li><p>Could it become executable code or a command?</p></li><li><p>Is the caller authorized to access this resource?</p></li><li><p>What permissions does this process have?</p></li><li><p>Could this value expose a secret?</p></li><li><p>What happens when the operation fails?</p></li><li><p>Would the logs help investigate an attack without exposing sensitive information?</p></li></ul><p>Secure coding is not a separate step performed after the application is finished. It is the result of many small, deliberate decisions made throughout the codebase.</p></body></html>