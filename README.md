```cpp
#include<iostream>
#include<string>
using namespace std;
struct Product{
  int id;
  string name;
  double price;
  int quantity;
  Product*next; 
};
Product*head=nullptr;
void addproduct(int id,string name,double price,int quantity){
    Product*temp=head;
    while(temp!=nullptr){
        if(temp->id==id){
            cout<<"Error: Product ID already exists!"<<endl;
            return;
        }
        temp=temp->next;
    }
    Product*newproduct=new Product{id,name,price,quantity};
    if(head==nullptr){
        head=newproduct;
    }
    else{
        Product*current=head;
        while(current->next!=nullptr){
            current=current->next;
        }
        current->next=newproduct;
    }
    cout<<"Product added successfully!"<<endl;
}
int main ()
{
    int choice;
    do{
    cout<<"\n====Construction Material Management System===="<<endl;
    cout<<"1. Add to Cart Product"<<endl;
    cout<<"2. Delete Product"<<endl;
    cout<<"3. Update Product"<<endl;
    cout<<"4. Search Product"<<endl;
    cout<<"5. Display All Products"<<endl;
    cout<<"6. Calculate Total Cost"<<endl;
    cout<<"7. Undo Operation"<<endl;
    cout<<"8. Redo Operation"<<endl;
    cout<<"9. Add Restock Request (Queue)"<<endl;
    cout<<"10. Process Restock Request (Queue)"<<endl;
    cout<<"11. Exit"<<endl;
    cout<<"Enter your choice: ";
    cin>>choice;
    switch (choice){
        case 1:{
            int id;
            string name;
            double price;
            int quantity;
            cout<<"Enter Product ID:";
            cin>>id;
            cout<<"Enter Product Name:";
            cin>>name;
            cout<<"Enter Product Price:";
            cin>>price;
            cout<<"Enter Quantity:";
            cin>>quantity;
            addproduct(id,name,price,quantity);
            break;
        }
        case 11:
        cout<<"Exiting program. Thank you!"<<endl;
        default:
        cout<<"This option is not implemented yet!"<<endl;
    }
    }
    while(choice!=11);
    return 0;
}
```