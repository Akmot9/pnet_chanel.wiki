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

## Explication 
- `datalink::interfaces()`renvoie un vecteur d'interfaces réseau.
- Chaque interface est de type `NetworkInterface` qui a plusieur champs comme `name`, `index`, `ips`, etc, que voux pouvez utiliser pour obtenir des informations sur l'interface. 

Et voilà, vous avez maintenant un petit programme qui peut récupérer des informations sur toutes les interfaces réseau de votre système en utilisant la bibliothèque pnet en Rust. Vous pouvez étendre ce code pour effectuer des tâches plus complexes comme la capture de paquets, le filtrage, etc.