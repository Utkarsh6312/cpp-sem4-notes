
### 1st
```cpp
#include <iostream>

#define DEFAULT_SIZE 2

// Stack structure definition
typedef struct {
    int top;
    int *data;
    int size;
} STACK;

// 1. Create: Allocate STACK structure and its data array dynamically
int create(STACK **ppStack, int size = DEFAULT_SIZE) {
    if (ppStack == nullptr) return 1; // Failure
    
    *ppStack = new STACK;             // Allocate structure
    (*ppStack)->size = size;
    (*ppStack)->top = -1;             // Initialize as empty
    (*ppStack)->data = new int[size]; // Allocate data array
    
    return 0; // Success
}

// 2. Create: Only initialize elements and allocate array for existing STACK
int create(STACK * const pStack, int size = DEFAULT_SIZE) {
    if (pStack == nullptr) return 1;
    
    pStack->size = size;
    pStack->top = -1;
    pStack->data = new int[size];
    
    return 0;
}

// 3. Push: Add data to stack
int push(STACK * const pStack, const int& data) {
    if (pStack == nullptr || pStack->data == nullptr) return 1;
    if (pStack->top >= pStack->size - 1) return 1; // Stack full (Overflow)
    
    pStack->top++;
    pStack->data[pStack->top] = data;
    return 0;
}

// 4. Pop: Remove top element and store in data reference
int pop(STACK * const pStack, int &data) {
    if (pStack == nullptr || pStack->data == nullptr) return 1;
    if (pStack->top == -1) return 1; // Stack empty (Underflow)
    
    data = pStack->data[pStack->top];
    pStack->top--;
    return 0;
}

// 5. Peek: View top element without removing
int peek(const STACK *pStack, int &data) {
    if (pStack == nullptr || pStack->data == nullptr) return 1;
    if (pStack->top == -1) return 1;
    
    data = pStack->data[pStack->top];
    return 0;
}

// 6. Destroy: Cleanup array and free the stack pointer itself
int destroy(STACK **ppStack) {
    if (ppStack == nullptr || *ppStack == nullptr) return 1;
    
    delete[] (*ppStack)->data; // Free the array
    delete *ppStack;           // Free the STACK struct
    *ppStack = nullptr;        // Prevent dangling pointer
    return 0;
}

// 7. Destroy: Cleanup array but don't free the stack struct
int destroy(STACK * const pStack) {
    if (pStack == nullptr) return 1;
    
    delete[] pStack->data;
    pStack->data = nullptr;
    pStack->size = 0;
    pStack->top = -1;
    return 0;
}

// 8. Print: Output elements top-to-bottom
void print(const STACK * const pStack) {
    if (pStack == nullptr || pStack->data == nullptr || pStack->top == -1) {
        std::cout << "Empty\n";
        return;
    }
    
    for (int i = pStack->top; i >= 0; i--) {
        std::cout << pStack->data[i] << (i == 0 ? "" : " ");
    }
    std::cout << "\n";
}

// Test Program (From the problem statement)
int main() {
    int val = 0;
    STACK *pS = nullptr; print(pS);
    
    create(&pS); pop(pS, val); print(pS);
    push(pS, 10); push(pS, 20); push(pS, 30); // 30 will fail due to DEFAULT_SIZE=2
    print(pS);
    
    peek(pS, val); pop(pS, val); print(pS);
    destroy(&pS); print(pS);

    STACK s; print(&s);
    create(&s, 2); pop(&s, val); print(&s);
    push(&s, 10); push(&s, 20); push(&s, 30);
    print(&s);
    
    peek(&s, val); pop(&s, val); print(&s);
    destroy(&s); print(&s);
    
    return 0;
}
```


```cpp
// Yeh file ek simple dynamic stack data structure ko C++ mein implement karta hai.
// Ismein stack ke basic operations jaise create, push, pop, peek, destroy aur print
// shamil hain.

#include <iostream> // Input/output operations ke liye standard library include karte
                    // hain.

#define DEFAULT_SIZE 2 // Stack ka default size define karte hain. Agar koi size specify
                       // nahi kiya gaya, toh 2 elements store honge.

// Stack structure definition
typedef struct {
    int top;   // 'top' variable stack ke sabse upar wale element ka index store karta
               // hai.
               // Agar stack empty hai, toh 'top' ki value -1 hoti hai.
    int *data; // 'data' ek pointer hai jo stack ke elements (integers) ko store karne
               // wale dynamic array ko point karega.
    int size;  // 'size' stack ki total capacity batata hai, matlab kitne elements store
               // ho sakte hain.
} STACK;

// 1. Create: Allocate STACK structure aur uska data array dynamically
// Yeh function ek naya STACK structure aur uske andar ka data array dynamically
// allocate karta hai.
// ppStack ek pointer-to-pointer hai, jisse hum main function mein pS ko modify kar
// sakte hain.
int create(STACK **ppStack, int size /*= DEFAULT_SIZE*/) {
    if (ppStack == nullptr) return 1; // Agar ppStack hi invalid hai (null hai), toh hum
                                      // kuch nahi kar sakte, error return kar do.
    
    *ppStack = new STACK;             // Yahan hum STACK structure ke liye memory
                                      // allocate kar rahe hain heap par.
                                      // *ppStack ab us naye STACK object ko point
                                      // karega.
    (*ppStack)->size = size;          // Stack ki capacity set kar rahe hain.
    (*ppStack)->top = -1;             // Shuru mein stack empty hota hai, isliye 'top'
                                      // ko -1 set kar rahe hain.
    (*ppStack)->data = new int[size]; // Ab stack ke elements store karne ke liye ek
                                      // integer array allocate kar rahe hain heap par.
    
    return 0; // Sab theek raha, toh success.
}

// 2. Create: Only initialize elements aur allocate array for existing STACK
// Yeh function ek existing STACK structure ke liye 'data' array ko initialize aur
// allocate karta hai.
// pStack ek const pointer hai, matlab yeh dusre STACK ko point nahi kar sakta,
// but pStack jise point kar raha hai uske contents modify ho sakte hain.
int create(STACK * const pStack, int size /*= DEFAULT_SIZE*/) {
    if (pStack == nullptr) return 1; // Agar pStack hi invalid hai, toh error.
    
    pStack->size = size;             // Stack ki capacity set kar rahe hain.
    pStack->top = -1;                // Stack ko empty initialize kar rahe hain.
    pStack->data = new int[size];    // Elements store karne ke liye naya array allocate
                                     // kar rahe hain.
    
    return 0; // Success.
}

// 3. Push: Stack mein data add karna
// Yeh function stack mein ek naya element add karta hai.
int push(STACK * const pStack, const int& data) {
    if (pStack == nullptr || pStack->data == nullptr) return 1; // Agar stack ya uska
                                                                // data array invalid
                                                                // hai, toh error.
    if (pStack->top >= pStack->size - 1) return 1; // Agar 'top' index 'size - 1' ke
                                                   // barabar ya usse zyada ho gaya,
                                                   // toh stack full hai (Overflow). Aur
                                                   // elements add nahi ho sakte.
    
    pStack->top++;                                 // 'top' ko ek se badha do, naye
                                                   // element ke liye jagah banane ke
                                                   // liye.
    pStack->data[pStack->top] = data;              // Naye element ko 'top' position par
                                                   // store kar do.
    return 0; // Success.
}

// 4. Pop: Top element remove karna aur uski value data reference mein store karna
// Yeh function stack ke top se ek element remove karta hai aur uski value 'data'
// reference mein store karta hai.
int pop(STACK * const pStack, int &data) {
    if (pStack == nullptr || pStack->data == nullptr) return 1; // Stack ya uska data
                                                                // array invalid hai,
                                                                // toh error.
    if (pStack->top == -1) return 1; // Agar 'top' -1 hai, matlab stack empty hai
                                     // (Underflow). Kuch remove karne ke liye hai hi
                                     // nahi.
    
    data = pStack->data[pStack->top]; // Top element ki value 'data' mein copy kar lo.
    pStack->top--;                     // 'top' ko ek se kam kar do, matlab ab woh
                                       // element stack ka part nahi raha.
    return 0; // Success.
}

// 5. Peek: Top element ko dekhna bina remove kiye
// Yeh function stack ke top element ko dekhta hai, par use remove nahi karta.
int peek(const STACK *pStack, int &data) {
    if (pStack == nullptr || pStack->data == nullptr) return 1; // Stack ya uska data
                                                                // array invalid hai,
                                                                // toh error.
    if (pStack->top == -1) return 1; // Stack empty hai, toh kuch dekhne ke liye hai hi
                                     // nahi.
    
    data = pStack->data[pStack->top]; // Top element ki value 'data' mein copy kar lo.
    return 0; // Success.
}

// 6. Destroy: Cleanup array aur stack pointer ko free karna
// Yeh function dynamically allocated STACK structure aur uske 'data' array ko memory se
// free karta hai.
// ppStack pointer-to-pointer hai, jisse hum main function mein pS ko nullptr set kar
// sakte hain.
int destroy(STACK **ppStack) {
    if (ppStack == nullptr || *ppStack == nullptr) return 1; // Agar ppStack ya *ppStack
                                                             // invalid hai, toh error.
    
    delete[] (*ppStack)->data; // Sabse pehle 'data' array ko free karo, jo 'new
                               // int[size]' se allocate hua tha.
                               // 'delete[]' use karte hain array ke liye.
    delete *ppStack;           // Ab STACK structure ko free karo, jo 'new STACK' se
                               // allocate hua tha.
    *ppStack = nullptr;        // 'pS' ko 'nullptr' set kar do, taaki woh kisi invalid
                               // memory location ko point na kare
                               // (dangling pointer se bachne ke liye).
    return 0; // Success.
}

// 7. Destroy: Cleanup array but stack struct ko free nahi karna
// Yeh function ek existing STACK structure ke 'data' array ko memory se free karta hai,
// par STACK structure ko free nahi karta. Yeh tab useful hai jab STACK structure stack
// par
// ya global memory mein bana ho.
int destroy(STACK * const pStack) {
    if (pStack == nullptr) return 1; // Agar pStack invalid hai, toh error.
    
    delete[] pStack->data;           // 'data' array ko free karo.
    pStack->data = nullptr;          // 'data' pointer ko 'nullptr' set kar do.
    pStack->size = 0;                // Size ko 0 kar do.
    pStack->top = -1;                // 'top' ko -1 kar do, stack ko empty state mein
                                     // laane ke liye.
    return 0; // Success.
}

// 8. Print: Elements ko top-to-bottom output karna
// Yeh function stack ke elements ko top se bottom tak print karta hai.
void print(const STACK * const pStack) {
    // Agar stack invalid hai, uska data array invalid hai, ya stack empty hai, toh
    // "Empty" print karo.
    if (pStack == nullptr || pStack->data == nullptr || pStack->top == -1) {
        std::cout << "Empty\n";
        return;
    }
    
    // 'top' se shuru karke 0 tak loop chalao.
    for (int i = pStack->top; i >= 0; i--) {
        // Element print karo. Agar yeh last element hai (i.e., i == 0), toh space mat
        // do, warna space do.
        std::cout << pStack->data[i] << (i == 0 ? "" : " ");
    }
    std::cout << "\n"; // Line break.
}

// Test Program (From the problem statement)
int main() {
    int val = 0; // Ek variable 'val' banaya hai jisme hum pop ya peek kiye gaye values
                 // store karenge.
    STACK *pS = nullptr; // Ek STACK pointer 'pS' banaya hai aur use 'nullptr' se
                         // initialize kiya hai.
                         // Yeh heap par allocate hone wale stack ko point karega.
    print(pS);           // Empty stack print karne ki koshish. Output: Empty
    
    create(&pS);         // 'pS' ke liye stack allocate kar rahe hain (default size 2).
    pop(pS, val);        // Empty stack se pop karne ki koshish (yeh fail hoga, return
                         // 1).
    print(pS);           // Stack print karo. Output: Empty
    
    push(pS, 10);        // 10 push kiya. Stack: 10
    push(pS, 20);        // 20 push kiya. Stack: 20 10
    push(pS, 30);        // 30 push karne ki koshish. Yeh fail hoga kyunki default size
                         // 2 hai (Overflow).
    print(pS);           // Stack print karo. Output: 20 10
    
    peek(pS, val);       // Top element dekho (val = 20).
    pop(pS, val);        // Top element pop karo (val = 20). Stack: 10
    print(pS);           // Stack print karo. Output: 10
    
    destroy(&pS);        // 'pS' se associated memory free karo aur 'pS' ko 'nullptr'
                         // set karo.
    print(pS);           // Destroyed stack print karne ki koshish. Output: Empty
    
    std::cout << "\n--- Testing stack on stack memory ---\n\n"; // Separation ke liye.

    STACK s;             // Ek STACK object 's' stack memory par banaya hai.
                         // Abhi yeh uninitialized hai, iske members mein garbage values
                         // ho sakti hain.
    print(&s);           // 's' ko print karne ki koshish. Output: Empty (kyunki top -1
                         // nahi hai, but data null ho sakta hai)
                         // Note: Is case mein print function 'data == nullptr' check se
                         // 'Empty' print karega.
    
    create(&s, 2);       // 's' ke 'data' array ko allocate aur initialize kar rahe hain
                         // (size 2).
    pop(&s, val);        // Empty stack 's' se pop karne ki koshish (fail hoga).
    print(&s);           // Stack print karo. Output: Empty
    
    push(&s, 10);        // 10 push kiya. Stack: 10
    push(&s, 20);        // 20 push kiya. Stack: 20 10
    push(&s, 30);        // 30 push karne ki koshish (fail hoga, Overflow).
    print(&s);           // Stack print karo. Output: 20 10
    
    peek(&s, val);       // Top element dekho (val = 20).
    pop(&s, val);        // Top element pop karo (val = 20). Stack: 10
    print(&s);           // Stack print karo. Output: 10
    
    destroy(&s);         // 's' ke 'data' array ko free karo. 's' structure stack par
                         // bana hai, toh use 'delete' nahi karenge.
    print(&s);           // Destroyed stack 's' print karne ki koshish. Output: Empty
    
    return 0; // Program successfully complete hua.
}
```

### 2nd 
```cpp
#include <iostream>

#define DEFAULT_SIZE 2

// Stack structure definition
typedef struct {
    int top;
    int *data;
    int size;
} STACK;

// 1. Create: Allocate STACK structure and its data array dynamically
int create(STACK **ppStack, int size = DEFAULT_SIZE) {
    if (ppStack == nullptr) return 1; // Failure
    
    *ppStack = new STACK;             // Allocate structure
    (*ppStack)->size = size;
    (*ppStack)->top = -1;             // Initialize as empty
    (*ppStack)->data = new int[size]; // Allocate data array
    
    return 0; // Success
}

// 2. Create: Only initialize elements and allocate array for existing STACK
int create(STACK * const pStack, int size = DEFAULT_SIZE) {
    if (pStack == nullptr) return 1;
    
    pStack->size = size;
    pStack->top = -1;
    pStack->data = new int[size];
    
    return 0;
}

// 3. Push: Add data to stack
int push(STACK * const pStack, const int& data) {
    if (pStack == nullptr || pStack->data == nullptr) return 1;
    if (pStack->top >= pStack->size - 1) return 1; // Stack full (Overflow)
    
    pStack->top++;
    pStack->data[pStack->top] = data;
    return 0;
}

// 4. Pop: Remove top element and store in data reference
int pop(STACK * const pStack, int &data) {
    if (pStack == nullptr || pStack->data == nullptr) return 1;
    if (pStack->top == -1) return 1; // Stack empty (Underflow)
    
    data = pStack->data[pStack->top];
    pStack->top--;
    return 0;
}

// 5. Peek: View top element without removing
int peek(const STACK *pStack, int &data) {
    if (pStack == nullptr || pStack->data == nullptr) return 1;
    if (pStack->top == -1) return 1;
    
    data = pStack->data[pStack->top];
    return 0;
}

// 6. Destroy: Cleanup array and free the stack pointer itself
int destroy(STACK **ppStack) {
    if (ppStack == nullptr || *ppStack == nullptr) return 1;
    
    delete[] (*ppStack)->data; // Free the array
    delete *ppStack;           // Free the STACK struct
    *ppStack = nullptr;        // Prevent dangling pointer
    return 0;
}

// 7. Destroy: Cleanup array but don't free the stack struct
int destroy(STACK * const pStack) {
    if (pStack == nullptr) return 1;
    
    delete[] pStack->data;
    pStack->data = nullptr;
    pStack->size = 0;
    pStack->top = -1;
    return 0;
}

// 8. Print: Output elements top-to-bottom
void print(const STACK * const pStack) {
    if (pStack == nullptr || pStack->data == nullptr || pStack->top == -1) {
        std::cout << "Empty\n";
        return;
    }
    
    for (int i = pStack->top; i >= 0; i--) {
        std::cout << pStack->data[i] << (i == 0 ? "" : " ");
    }
    std::cout << "\n";
}

// Test Program (From the problem statement)
int main() {
    int val = 0;
    STACK *pS = nullptr; print(pS);
    
    create(&pS); pop(pS, val); print(pS);
    push(pS, 10); push(pS, 20); push(pS, 30); // 30 will fail due to DEFAULT_SIZE=2
    print(pS);
    
    peek(pS, val); pop(pS, val); print(pS);
    destroy(&pS); print(pS);

    STACK s; print(&s);
    create(&s, 2); pop(&s, val); print(&s);
    push(&s, 10); push(&s, 20); push(&s, 30);
    print(&s);
    
    peek(&s, val); pop(&s, val); print(&s);
    destroy(&s); print(&s);
    
    return 0;
}
```
```cpp
// Yeh file ek simple Stack data structure ko implement karti hai C++ mein.
// Ismein stack ke basic operations jaise create, push, pop, peek, aur destroy shamil
// hain.

#include <iostream> // Input/output operations ke liye yeh library include karte hain.

#define DEFAULT_SIZE 2 // Stack ka default size define kiya hai. Agar koi size nahi
                       // bataya toh 2 elements ki capacity hogi.

// Stack structure definition
// Yeh hamari custom Stack data type hai.
typedef struct {
    int top;    // 'top' variable stack ke sabse upar wale element ka index batata hai.
                // Agar stack empty hai toh -1 hota hai.
    int *data;  // 'data' ek integer array ka pointer hai jahan stack ke elements store
                // honge. Yeh dynamically allocate hoga.
    int size;   // 'size' stack ki total capacity batata hai, matlab kitne elements
                // store ho sakte hain.
} STACK;

// 1. Create: Allocate STACK structure and its data array dynamically
// Yeh function ek naya stack banata hai aur uske liye memory allocate karta hai.
// ppStack: Stack pointer ka address. Hum isse modify karenge taaki naya stack ispe
// point kare.
// size: Stack ki capacity. Agar nahi di toh DEFAULT_SIZE use hogi.
int create(STACK **ppStack, int size = DEFAULT_SIZE) {
    if (ppStack == nullptr) return 1; // Agar ppStack hi invalid hai, toh error (1
                                      // return).

    *ppStack = new STACK;             // Naya STACK structure dynamically allocate karte
                                      // hain.
    (*ppStack)->size = size;          // Stack ki capacity set karte hain.
    (*ppStack)->top = -1;             // Shuru mein stack empty hai, isliye top ko -1
                                      // set karte hain.
    (*ppStack)->data = new int[size]; // Stack ke elements store karne ke liye dynamic
                                      // array allocate karte hain.

    return 0; // Sab theek raha toh success (0 return).
}

// 2. Create: Only initialize elements and allocate array for existing STACK
// Yeh function ek pehle se bane hue STACK structure ko initialize karta hai.
// Matlab, STACK struct toh pehle se exist karta hai (jaise stack pe bana ho), bas uske
// andar ka data array allocate karna hai.
// pStack: Existing STACK structure ka pointer. 'const' matlab yeh pointer khud change
// nahi hoga, bas uske andar ki values change hongi.
// size: Stack ki capacity.
int create(STACK * const pStack, int size = DEFAULT_SIZE) {
    if (pStack == nullptr) return 1; // Agar pStack hi invalid hai, toh error.

    pStack->size = size;              // Stack ki capacity set karte hain.
    pStack->top = -1;                 // Shuru mein stack empty hai.
    pStack->data = new int[size];     // Elements store karne ke liye dynamic array
                                      // allocate karte hain.

    return 0; // Success.
}

// 3. Push: Add data to stack
// Yeh function stack mein ek naya element add karta hai (top par).
// pStack: Stack ka pointer.
// data: Woh value jo stack mein add karni hai. 'const int&' matlab value copy nahi
// hogi, reference se use hogi aur change nahi hogi.
int push(STACK * const pStack, const int& data) {
    if (pStack == nullptr || pStack->data == nullptr) return 1; // Agar stack ya uska
                                                                // data array invalid
                                                                // hai, toh error.
    if (pStack->top >= pStack->size - 1) return 1; // Agar stack full hai (overflow),
                                                   // toh error.

    pStack->top++;                                 // Top ko ek se badhate hain. Ab yeh
                                                   // naye element ki jagah hai.
    pStack->data[pStack->top] = data;              // Naye element ko stack ke top par
                                                   // rakhte hain.
    return 0; // Success.
}

// 4. Pop: Remove top element and store in data reference
// Yeh function stack ke sabse upar wale element ko hatata hai aur uski value return
// karta hai.
// pStack: Stack ka pointer.
// data: Woh variable jismein pop kiya hua element store hoga. 'int&' matlab reference
// se value return hogi.
int pop(STACK * const pStack, int &data) {
    if (pStack == nullptr || pStack->data == nullptr) return 1; // Agar stack ya uska
                                                                // data array invalid
                                                                // hai, toh error.
    if (pStack->top == -1) return 1; // Agar stack empty hai (underflow), toh error.

    data = pStack->data[pStack->top]; // Stack ke top element ki value 'data' mein store
                                      // karte hain.
    pStack->top--;                     // Top ko ek se kam karte hain, matlab woh
                                       // element ab stack ka part nahi raha.
    return 0; // Success.
}

// 5. Peek: View top element without removing
// Yeh function stack ke sabse upar wale element ko dekhta hai, lekin use stack se
// hatata nahi hai.
// pStack: Stack ka pointer. 'const' matlab yeh function stack ko modify nahi karega.
// data: Woh variable jismein top element ki value store hogi.
int peek(const STACK *pStack, int &data) {
    if (pStack == nullptr || pStack->data == nullptr) return 1; // Agar stack ya uska
                                                                // data array invalid
                                                                // hai, toh error.
    if (pStack->top == -1) return 1; // Agar stack empty hai, toh error.

    data = pStack->data[pStack->top]; // Stack ke top element ki value 'data' mein store
                                      // karte hain.
    return 0; // Success.
}

// 6. Destroy: Cleanup array and free the stack pointer itself
// Yeh function dynamically allocate kiye gaye stack ko puri tarah se memory se hata
// deta hai.
// ppStack: Stack pointer ka address. Isse hum stack ko delete karne ke baad nullptr set
// kar denge.
int destroy(STACK **ppStack) {
    if (ppStack == nullptr || *ppStack == nullptr) return 1; // Agar ppStack ya *ppStack
                                                             // invalid hai, toh error.

    delete[] (*ppStack)->data; // Stack ke andar ke data array ki memory free karte
                               // hain.
    delete *ppStack;           // STACK structure ki memory free karte hain.
    *ppStack = nullptr;        // Dangling pointer se bachne ke liye pointer ko nullptr
                               // set karte hain.
    return 0; // Success.
}

// 7. Destroy: Cleanup array but don't free the stack struct
// Yeh function ek existing stack ke andar ke data array ki memory free karta hai,
// lekin STACK structure ko khud free nahi karta (kyunki woh stack pe bana ho sakta
// hai).
// pStack: Stack ka pointer.
int destroy(STACK * const pStack) {
    if (pStack == nullptr) return 1; // Agar pStack invalid hai, toh error.

    delete[] pStack->data;    // Stack ke andar ke data array ki memory free karte hain.
    pStack->data = nullptr;   // Data pointer ko nullptr set karte hain.
    pStack->size = 0;         // Size ko 0 set karte hain.
    pStack->top = -1;         // Top ko -1 set karte hain, matlab stack ab empty aur
                              // uninitialized hai.
    return 0; // Success.
}

// 8. Print: Output elements top-to-bottom
// Yeh function stack ke elements ko top se bottom tak print karta hai.
// pStack: Stack ka pointer. 'const' matlab yeh function stack ko modify nahi karega.
void print(const STACK * const pStack) {
    // Agar stack invalid hai, uska data array invalid hai, ya stack empty hai, toh
    // "Empty" print karte hain.
    if (pStack == nullptr || pStack->data == nullptr || pStack->top == -1) {
        std::cout << "Empty\n";
        return;
    }

    // Top se shuru karke 0 index tak elements ko print karte hain.
    for (int i = pStack->top; i >= 0; i--) {
        std::cout << pStack->data[i] << (i == 0 ? "" : " "); // Har element ke baad
                                                             // space, last wale ke baad
                                                             // nahi.
    }
    std::cout << "\n"; // Line change karte hain.
}

// Test Program (From the problem statement)
int main() {
    int val = 0; // Pop aur peek ki values store karne ke liye variable.
    STACK *pS = nullptr; // Dynamically allocate hone wale stack ka pointer. Shuru mein
                         // nullptr.
    print(pS);           // Empty stack print karega. Output: Empty

    // Pehla create function call: naya stack allocate karega.
    create(&pS);         // pS ko allocate karega DEFAULT_SIZE (2) ke saath.
    pop(pS, val);        // Stack empty hai, toh pop fail hoga. Output: Empty
    print(pS);           // Output: Empty

    push(pS, 10);        // Stack mein 10 push kiya.
    push(pS, 20);        // Stack mein 20 push kiya.
    // DEFAULT_SIZE 2 hai, toh 30 push karne ki koshish fail ho jayegi (overflow).
    push(pS, 30);        // Yeh push fail hoga.
    print(pS);           // Output: 20 10

    peek(pS, val);       // Top element (20) ko dekhega, val mein 20 store hoga.
    pop(pS, val);        // Top element (20) ko pop karega, val mein 20 store hoga.
    print(pS);           // Output: 10

    destroy(&pS);        // Dynamically allocated stack ko puri tarah destroy karega aur
                         // pS ko nullptr set karega.
    print(pS);           // Output: Empty

    STACK s;             // Stack pe ek STACK structure banaya. Yeh dynamically
                         // allocated nahi hai.
    print(&s);           // Abhi 's' initialize nahi hua hai, toh garbage values ya
                         // crash ho sakta hai. Output: Empty (agar check pass ho gaya)

    // Dusra create function call: existing stack 's' ko initialize karega.
    create(&s, 2);       // 's' ko initialize karega size 2 ke saath.
    pop(&s, val);        // Stack empty hai, pop fail hoga. Output: Empty
    print(&s);           // Output: Empty

    push(&s, 10);        // Stack 's' mein 10 push kiya.
    push(&s, 20);        // Stack 's' mein 20 push kiya.
    // DEFAULT_SIZE 2 hai, toh 30 push karne ki koshish fail ho jayegi (overflow).
    push(&s, 30);        // Yeh push fail hoga.
    print(&s);           // Output: 20 10

    peek(&s, val);       // Top element (20) ko dekhega, val mein 20 store hoga.
    pop(&s, val);        // Top element (20) ko pop karega, val mein 20 store hoga.
    print(&s);           // Output: 10

    // Dusra destroy function call: 's' ke andar ke data array ko free karega, lekin 's'
    // struct ko nahi.
    destroy(&s);         // 's' ke data array ko destroy karega. 's' struct abhi bhi
                         // exist karta hai.
    print(&s);           // Output: Empty (kyunki 's' ka data array null ho gaya aur top
                         // -1 ho gaya)

    return 0; // Program successfully complete hua.
}
```