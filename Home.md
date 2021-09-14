Welcome to the height_binary_search_tree wiki!

int getHeight(struct node* root){
if(root==NULL){ 
return -1;
}
else{
int lh=getHeight(root->left);
int rh=getHeight(root->right);
return max(lh,rh)+1;
}


         (9)
        /   \
      (2)    (5)
      /      /  \
     (1)   (4)  (6)
                  \
                   (7)
                                             