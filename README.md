```cpp
#include<iostream>
#include<string>
#include <queue>
#include<stack>
using namespace std;
struct Product{
  int id;
  string name;
  double price;
  int quantity;
  Product*next; 
};
struct Action {
    string type;//"ADD","DELETE","UPDATE"
    int id;
    string name;
    double price;
    int quantity;
};
Product*head=nullptr;
stack<Action> undoStack;
stack<Action> redoStack;
queue<string>restockQueue;
// Function Prototypes
void addProduct(int id,string name,double price,int quantity,bool recordAction=true);
void deleteProduct(int id,bool recordAction=true);
void updateProduct(int id,double newPrice,int newQty,bool recordAction=true);
void searchProduct();
void displayProducts();
void calculateTotalCost();
void undoOperation();
void redoOperation();
void addRestockRequest();
void processRestockRequest();
void addproduct(int id,string name,double price,int quantity){
    Product*temp=head;
    while(temp!=nullptr){
        if(temp->id==id){
            cout<<"Error: Product ID already exists!"<<endl;
            return;
        }
        temp=temp->next;
    }
    Product*newproduct=new Product{id,name,price,quantity,nullptr};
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
void deleteproduct(int id){
    if(head==nullptr){
        cout<<"No product available!"<<endl;
        return;
    }
    Product*temp=head;
    Product*prev=nullptr;
    while(temp!=nullptr && temp->id!=id){
        prev=temp;
        temp=temp->next;
    }

    if(temp==nullptr){
        cout<<"Product not found!"<<endl;
        return;
    }
    if (prev==nullptr){
        head=temp->next;
    }
    else{
        prev->next=temp->next;
    }
    delete temp;
    cout<<"Product deleted successfully!"<<endl;
}
void updateproduct(int id, double newPrice, int newQty, bool recordAction=true) {
    Product* current = head;
    while(current != nullptr && current->id != id) {
        current = current->next;
    }
    if(current == nullptr) {
        cout << "Product ID not found!\n";
        return;
    }
    if(recordAction) {
        undoStack.push({"UPDATE", current->id, current->name, current->price, current->quantity});
        while(!redoStack.empty())
            redoStack.pop();
    }
    current->price = newPrice;
    current->quantity = newQty;
    cout << "Product updated successfully!\n";
}
//4.Search Product
void searchProduct(){
    int id;
    cout<<"Enter Product ID to search: ";
    cin>>id;
    Product*current=head;
    while(current!=nullptr){
        if(current->id==id){
            cout<<"\n--- Product Found ---\n";
            cout<<"ID: "<<current->id<<"\n";
            cout<<"Name: "<<current->name<<"\n";
            cout<<"Price: "<<current->price<<"\n";
            cout<<"Quantity: "<<current->quantity<<"\n";
            return;
        }
        current=current->next;
    }
    cout<<"Product not found!\n";
}
void displayProducts(){
    if(head==nullptr){
        cout<<"Inventory is empty!\n";
        return;
    }
    cout<<"\n=========================================\n";
    cout<<"        CONSTRUCTION MATERIAL INVENTORY\n";
    cout<<"=========================================\n";
    cout<<"ID\tName\t\tPrice\tQuantity\n";
    cout<<"-----------------------------------------\n";
    Product*current=head;
    while(current!=nullptr){
        cout<<current->id<<"\t"<<current->name<<"\t\t"<<current->price<<"\t"<<current->quantity <<"\n";
        current=current->next;
    }
    cout<<"=========================================\n";
}
//6.Calculate Total Inventory Cost
void calculateTotalCost(){
    double totalCost=0;
    Product* current=head;
    while (current!=nullptr) {
        totalCost+=(current->price*current->quantity);
        current=current->next;
    }
    cout<<"Total Cost of All Materials in Inventory: "<<totalCost<<" BDT\n";
}
// 7. Undo Operation
void undoOperation() {
    if (undoStack.empty()) {
        cout << "Nothing to Undo!\n";
        return;
    }

    Action lastAction = undoStack.top();
    undoStack.pop();

    if (lastAction.type == "ADD") {
        // Reverse of ADD is DELETE
        deleteProduct(lastAction.id, false);
        redoStack.push(lastAction);
        cout << "Undo successful (Added product removed).\n";
    }
    else if (lastAction.type == "DELETE") {
        // Reverse of DELETE is ADD back
        addProduct(lastAction.id, lastAction.name, lastAction.price, lastAction.quantity, false);
        redoStack.push(lastAction);
        cout << "Undo successful (Deleted product restored).\n";
    }
    else if (lastAction.type == "UPDATE") {
        // Find current state to push to redo, then restore old state
        Product* current = head;
        while (current != nullptr && current->id != lastAction.id) {
            current = current->next;
        }
        if (current != nullptr) {
            redoStack.push({"UPDATE", current->id, current->name, current->price, current->quantity});
            current->price = lastAction.price;
            current->quantity = lastAction.quantity;
            cout << "Undo successful (Product update reverted).\n";
        }
    }
}
// 8. Redo Operation
void redoOperation() {
    if (redoStack.empty()) {
        cout << "Nothing to Redo!\n";
        return;
    }

    Action nextAction = redoStack.top();
    redoStack.pop();

    if (nextAction.type == "ADD") {
        addProduct(nextAction.id, nextAction.name, nextAction.price, nextAction.quantity, true);
        cout << "Redo successful.\n";
    }
    else if (nextAction.type == "DELETE") {
        deleteProduct(nextAction.id, true);
        cout << "Redo successful.\n";
    }
    else if (nextAction.type == "UPDATE") {
        updateProduct(nextAction.id, nextAction.price, nextAction.quantity, true);
        cout << "Redo successful.\n";
    }
}
// 9. Queue: Add Restock Request (FIFO)
void addRestockRequest() {
    string materialName;
    cout << "Enter material name for restock request: ";
    cin >> materialName;
    restockQueue.push(materialName);
    cout << "Restock request added to queue successfully!\n";
}
// 10. Queue: Process Restock Request
void processRestockRequest() {
    if (restockQueue.empty()) {
        cout << "No pending restock requests!\n";
        return;
    }
    cout << "Processing restock request for: " << restockQueue.front() << "\n";
    restockQueue.pop();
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
        case 2:{
            int id;
            cout<<"Enter Product ID to delete: ";
            cin>>id;
            deleteproduct(id);
            break;
    }
        case 3: {
            int id, qty;
            double price;
            cout << "Enter Product ID to update: ";
            cin >> id;
            cout << "Enter New Price: ";
            cin >> price;
            cout << "Enter New Quantity: ";
            cin >> qty;
            updateproduct(id, price, qty);
            break;
    }
        case 4:
            searchProduct();
            break;
        case 5:
            displayProducts();
            break;
        case 6:
            calculateTotalCost();
            break;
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
