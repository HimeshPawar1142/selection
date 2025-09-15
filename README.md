# selection
#include <iostream>
using namespace std;
struct node{
    int data ;
    
    node* left;
    node* right;
    node(int val){
        data =val;
        left=right=nullptr;
    }
};
node * insert (node * root , int val){
    if(root ==nullptr){
        return new node(val);
        
    } else if (val < root->data){
        root->left =insert(root->left,val);
    
} else if (val>root ->data){
    root->right =insert(root->right,val);
    
}
return root;
}
void inorder(node*root)
{
    if (root){
        inorder(root->left);
        cout<<root->data<<" ";
        inorder(root->right);
    }
}
int main() {
    int n;
    cout<<"enter no of nodes:";
    cin>>n;
    int * arr= new int [n];
    for(int i=0;i<n;i++){
        cin>>arr[i];
    
        node * root = nullptr;
        for(int i=0;i<n;i++){
            root=insert (root,arr[i]);
        }
        cout<<endl;
        inorder(root);
    }
    
}
