```rust
extern crate pnet;

use pnet::datalink;

fn main() {
    // Obtenir la liste des interfaces réseau
    let all_interfaces = datalink::interfaces();
    
    // Afficher les informations sur chaque interface
    for interface in all_interfaces {
        println!("Nom : {:?}", interface.name);
        println!("Index : {:?}", interface.index);
        println!("Adresses IP : {:?}", interface.ips);
        println!("Flags : {:?}", interface.flags);
        println!("---------");
    }
}

```