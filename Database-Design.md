Database: MongoDB
Version: 3.0

Schema:
The DB design has four documents namely User, Product, Coupon and Report. 
// UserDocument   
{
  _id: 'Unique User Id',  
  name: 'User Name',  
  emailId: 'User email id'  
}

   
// Product Document   
{   
  _id: 'Unique Product Id',   
  userId: '_id of User Document',   
  name: 'Product Name',   
  description: 'Product Description'   
}

// Coupon Document     
{   
  _id: 'Unique Coupon Id',   
  userId: '_id of User Document',   
  productId: '_id of Product Document',    
  totalBudget: 'Total Budget',        
  coupons: [  
    {   
      code: 'Coupon Code',    
      value: 'Coupon Value',   
      count: 'total count',    
      redeemedCount: 'Consumed Coupons',   
      startDate: 'Start Date',    
      endDate: 'End Date'   
    }   
  ]   
}


// Report Document    
{   
  _id: 'Unique Id',     
  couponId: '_id of Coupon Document',    
  soldDate: 'Date'    
}



