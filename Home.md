Welcome to the coupon_management_api wiki!

API details:

1. Post : http://localhost:8080/coupon 
for creating cart-wise coupon
input: 
{
    "type":"cart-wise",
    "details": {
        "threshold": 35,
        "discount": 7
    }
}

2. Post: http://localhost:8080/coupon 
for creating product-wise coupon
input:
{
    "type":"product-wise",
    "details": {
        "price":80,
        "discount":10,
        "product_id":8
    }
}

3. Post: http://localhost:8080/coupon 
for creating buy and get coupon
input:
{
    "type":"BxGy",
    "details": {
        "buy_products": [
            {"product_id": 4, "quantity":3},
            {"product_id": 5, "quantity":3}
        ],
        "get_products": [
            {"product_id": 2, "quantity":2}
        ],
        "repetition_limit": 2
    }
}

4. Get: http://localhost:8080/coupon
Get all coupons

5. Get: http://localhost:8080/coupon/3
Get coupon with coupon id

6. Put: http://localhost:8080/coupon/3
Update coupon, input is same as creating coupon.
input:
{
    "type":"BxGy",
    "details": {
        "buy_products": [
            {"product_id": 2, "quantity":3},
            {"product_id": 3, "quantity":3}
        ],
        "get_products": [
            {"product_id": 1, "quantity":2}
        ],
        "repetition_limit": 2
    }
}

7. Delete: http://localhost:8080/coupon/3
To delete coupon

8. Post: localhost:8080/applicable-coupons
to fetch applicable coupon based on cart
input:
{
    "cart": {
        "items": [
            {"product_id": 2, "quantity":4, "price":20},
            {"product_id": 3, "quantity":6, "price":30},
            {"product_id": 1, "quantity":2, "price":10}
        ]
    }
}

9. Post: localhost:8080/apply-coupons/3
Apply a coupon to the cart
input:
{
    "cart": {
        "items": [
            {"product_id": 2, "quantity":4, "price":20},
            {"product-id": 3, "quantity":6, "price":30},
            {"product_id": 1, "quantity":2, "price":10}
        ]
    }
}

============================================================================