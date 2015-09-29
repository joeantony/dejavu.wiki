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

// Campaign Document     
{   
  _id: 'Unique Campaign Id',   
  name : 'Name of the campaign',  
  userId: '_id of User Document',   
  productId: '_id of Product Document',    
  totalBudget: 'Total Budget',        
  coupons: [  
    {   
      code: 'Coupon Code',    
      value: 'Coupon Value',   
      count: 'total count',    
      redeemedCount: 'Consumed Coupons'         
    }   
  ],
  startDate: 'Start Date of the campaign',    
  endDate: 'End Date ofthe campaign'   
}


// Redemptions Document    
{   
  _id: 'Unique Id',     
  campaignId: '_id of Campaign Document',  
  couponCode : 'code of the coupon',     
  redeemedDate: 'Date'    
}



