# ssh-based-


"""SSH Master - Remote Process Execution"""
import paramiko
import sys
from concurrent.futures import ThreadPoolExecutor, as_completed

class SSHMaster:
    def __init__(self, timeout=30):
        self.timeout = timeout
        self.hosts = []
        self.allowed_commands = ['echo', 'ls', 'pwd', 'whoami', 'hostname', 'uname', 
                                'python', 'ping', 'date']
    
    def add_host(self, host, username, password=None, key_file=None, port=22):
        self.hosts.append({
            'host': host,
            'username': username,
            'password': password,
            'key_file': key_file,
            'port': port,
            'id': f"{username}@{host}"
        })
        print(f"Added host: {username}@{host}")
    
    def test_connections(self):
        print(f"\nTesting {len(self.hosts)} hosts...")
        for host in self.hosts:
            try:
                client = self.create_client(host)
                stdin, stdout, stderr = client.exec_command('echo test', timeout=5)
                if stdout.read().decode().strip() == 'test':
                    print(f"{host['id']}: Connected")
                client.close()
            except Exception as e:
                print(f"{host['id']}: Failed - {e}")
    
    def execute(self, command, host_id=None):
        if command.split()[0] not in self.allowed_commands:
            print(f"Command not allowed: {command.split()[0]}")
            return
        
        targets = [h for h in self.hosts if h['id'] == host_id] if host_id else self.hosts
        if not targets:
            print("No matching hosts")
            return
        
        print(f"\nExecuting on {len(targets)} host(s): {command}")
        with ThreadPoolExecutor(max_workers=len(targets)) as executor:
            futures = {executor.submit(self.execute_on_host, h, command): h for h in targets}
            for future in as_completed(futures):
                host = futures[future]
                try:
                    result = future.result()
                    self.display_result(host['id'], result)
                except Exception as e:
                    print(f"\n{host['id']}: Failed - {e}")
    
    def execute_on_host(self, host, command):
        import time
        client = self.create_client(host)
        start = time.time()
        try:
            stdin, stdout, stderr = client.exec_command(command, timeout=self.timeout)
            output = stdout.read().decode()
            error = stderr.read().decode()
            code = stdout.channel.recv_exit_status()
            duration = time.time() - start
            return {
                'success': code == 0,
                'output': output if output else error,
                'duration': duration
            }
        finally:
            client.close()
    
    def create_client(self, host):
        client = paramiko.SSHClient()
        client.set_missing_host_key_policy(paramiko.AutoAddPolicy())
        kwargs = {
            'hostname': host['host'],
            'port': host['port'],
            'username': host['username'],
            'timeout': 10
        }
        if host['key_file']:
            kwargs['key_filename'] = host['key_file']
        elif host['password']:
            kwargs['password'] = host['password']
        client.connect(**kwargs)
        return client
    
    def display_result(self, host_id, result):
        print(f"\n--- {host_id} ---")
        print(f"Status: {'Success' if result['success'] else 'Failed'}")
        print(f"Duration: {result['duration']:.2f}s")
        print(result['output'].strip() if result['output'] else '(no output)')
    
    def list_hosts(self):
        if not self.hosts:
            print("No hosts configured")
            return
        print(f"\n{'Host ID':<30} {'Host':<20} {'Port'}")
        print("-" * 60)
        for h in self.hosts:
            print(f"{h['id']:<30} {h['host']:<20} {h['port']}")
        print()
    
    def interactive(self):
        print("\nCommands: hosts, test, exec <host_id> <cmd>, broadcast <cmd>, exit\n")
        while True:
            try:
                cmd = input(">>> ").strip()
                if not cmd:
                    continue
                
                parts = cmd.split(maxsplit=1)
                action = parts[0].lower()
                
                if action == 'exit':
                    break
                elif action == 'hosts':
                    self.list_hosts()
                elif action == 'test':
                    self.test_connections()
                elif action == 'exec' and len(parts) > 1:
                    args = parts[1].split(maxsplit=1)
                    if len(args) == 2:
                        self.execute(args[1], args[0])
                elif action == 'broadcast' and len(parts) > 1:
                    self.execute(parts[1])
            except (KeyboardInterrupt, EOFError):
                break

if __name__ == '__main__':
    import argparse
    parser = argparse.ArgumentParser()
    parser.add_argument('--timeout', type=int, default=30)
    args = parser.parse_args()
    
    master = SSHMaster(args.timeout)
    
    # Configure hosts here
    # master.add_host('192.168.1.100', 'user', password='pass')
    # master.add_host('192.168.1.101', 'user', key_file='~/.ssh/id_rsa')
    
    print("SSH Master - Configure hosts in the script")
    master.interactive()
