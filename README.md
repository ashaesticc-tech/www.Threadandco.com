# www.Threadandco.com
A clothing store that provides you with one of the best printed clothes in Pakistan.
// THREAD&CO - console version of the store
// Build:  g++ -std=c++17 -Wall -o threadandco threadandco.cpp
// Run:    ./threadandco
#include <cctype>
#include <cstdlib>
#include <iomanip>
#include <iostream>
#include <sstream>
#include <string>
#include <vector>
using namespace std;

const string WHATSAPP_NUMBER = "923254925167";   // +92 325 4925167
const string WHATSAPP_SHOWN  = "+92 325 4925167";
const string INSTAGRAM       = "@ashir._.27";

struct Product {
    string name;
    string category;   // tees, hoodies, jeans
    int    price;
    bool   hasSleeves; // only T-shirts
    bool   isJeans;    // jeans use Black/Blue/Grey
    bool   bestSeller = false;
};

struct CartItem {
    int    product;    // index into products
    string options;    // e.g. "Half sleeves, Medium, Black"
    int    qty;
};

vector<Product> products = {
    {"Hulk printed tee",                "tees",    1750, true,  false},
    {"Goku printed tee",                "tees",    1750, true,  false},
    {"Spiderman printed tee",           "tees",    1750, true,  false},
    {"Batman themed tee",               "tees",    1750, true,  false},
    {"\"UNSTABLE\" hoodie",             "hoodies", 2500, false, false},
    {"Surf Hoodie",      "hoodies", 2500, false, false},
    {"\"GODFATHER\" hoodie",            "hoodies", 2700, false, false, true},
    {"Baggy fit denim jeans",           "jeans",   2500, false, true},
    {"Straight fit denim jeans",        "jeans",   2200, false, true},
};
vector<CartItem> cart;

// ---------- input helpers ----------
string readLine(const string& prompt) {
    cout << prompt;
    string s;
    if (!getline(cin, s)) { cout << "\n"; exit(0); }
    return s;
}

int readInt(const string& prompt, int lo, int hi) {
    while (true) {
        string s = readLine(prompt);
        try {
            size_t pos = 0;
            int v = stoi(s, &pos);
            if (pos == s.size() && v >= lo && v <= hi) return v;
        } catch (...) {}
        cout << "Please enter a number from " << lo << " to " << hi << ".\n";
    }
}

string choose(const string& title, const vector<string>& opts) {
    cout << "\n" << title << "\n";
    for (size_t i = 0; i < opts.size(); ++i)
        cout << "  (" << i + 1 << ") " << opts[i] << "\n";
    return opts[readInt("Select: ", 1, (int)opts.size()) - 1];
}

string urlEncode(const string& s) {
    ostringstream o;
    o << hex << uppercase;
    for (unsigned char c : s) {
        if (isalnum(c) || c == '-' || c == '_' || c == '.' || c == '~') o << c;
        else o << '%' << setw(2) << setfill('0') << (int)c;
    }
    return o.str();
}

string rs(int n) { return "Rs " + to_string(n); }

// ---------- store logic ----------
void addToCart(int idx) {
    const Product& p = products[idx];
    cout << "\n=== " << p.name << " - " << rs(p.price) << (p.bestSeller ? "  [BEST SELLER]" : "") << " ===";

    string sleeves;
    if (p.hasSleeves) sleeves = choose("Sleeves", {"Full sleeves", "Half sleeves"});

    string size = choose("Size", {"Small", "Medium", "Large", "XL", "Custom"});
    if (size == "Custom") {
        string m;
        while (m.empty()) m = readLine("Your measurements (chest, length, waist...): ");
        size += " - " + m;
    }

    string color = p.isJeans ? choose("Color", {"Black", "Blue"})
                             : choose("Color", {"White", "Black", "Grey"});

    string options = (p.hasSleeves ? sleeves + ", " : "") + size + ", " + color;

    cout << "\n" << p.name << " (" << options << ") - " << rs(p.price) << "\n";
    if (readInt("(1) Add to cart   (0) Cancel: ", 0, 1) == 0) return;

    for (auto& c : cart)
        if (c.product == idx && c.options == options) { c.qty++; cout << "Added to cart.\n"; return; }
    cart.push_back({idx, options, 1});
    cout << "Added to cart.\n";
}

void browse(const string& category, const string& title) {
    while (true) {
        cout << "\n--- " << title << " ---\n";
        vector<int> idx;
        for (size_t i = 0; i < products.size(); ++i)
            if (products[i].category == category) {
                idx.push_back((int)i);
                cout << "  (" << idx.size() << ") " << products[i].name << "  " << rs(products[i].price)
                     << (products[i].bestSeller ? "  [BEST SELLER]" : "") << "\n";
            }
        cout << "  (0) Back\n";
        int pick = readInt("Select: ", 0, (int)idx.size());
        if (pick == 0) return;
        addToCart(idx[pick - 1]);
    }
}

int cartTotal() {
    int t = 0;
    for (auto& c : cart) t += c.qty * products[c.product].price;
    return t;
}

void showCart() {
    while (true) {
        cout << "\n--- Your cart ---\n";
        if (cart.empty()) { cout << "Your cart is empty.\n"; return; }
        for (size_t i = 0; i < cart.size(); ++i) {
            const Product& p = products[cart[i].product];
            cout << "  (" << i + 1 << ") " << cart[i].qty << " x " << p.name
                 << " [" << cart[i].options << "]  " << rs(cart[i].qty * p.price) << "\n";
        }
        cout << "Total: " << rs(cartTotal()) << "\n";
        int n = readInt("Enter an item number to remove one, or 0 to go back: ", 0, (int)cart.size());
        if (n == 0) return;
        if (--cart[n - 1].qty <= 0) cart.erase(cart.begin() + (n - 1));
    }
}

void checkout() {
    if (cart.empty()) { cout << "\nYour cart is empty.\n"; return; }
    cout << "\n--- Checkout ---\n";
    string name, phone, address;
    while (name.empty())    name    = readLine("Full name: ");
    while (phone.empty())   phone   = readLine("Phone number: ");
    while (address.empty()) address = readLine("Delivery address: ");

    ostringstream msg;
    msg << "New order - THREAD&CO\n";
    for (auto& c : cart) {
        const Product& p = products[c.product];
        msg << c.qty << " x " << p.name << " (" << c.options << ") - " << rs(c.qty * p.price) << "\n";
    }
    msg << "Total: " << rs(cartTotal()) << "\nName: " << name
        << "\nPhone: " << phone << "\nAddress: " << address;

    cout << "\n===== ORDER SUMMARY =====\n" << msg.str() << "\n=========================\n";
    cout << "\nOpen this link to send the order on WhatsApp:\n"
         << "https://wa.me/" << WHATSAPP_NUMBER << "?text=" << urlEncode(msg.str()) << "\n";
}

void customPrinting() {
    cout << "\n--- Custom printing ---\n"
         << "Send us your design and we'll print it.\n"
         << "WhatsApp:  " << WHATSAPP_SHOWN << "\n"
         << "Instagram: " << INSTAGRAM << "\n";
}

int main() {
    cout << "=====================\n   THREAD&CO STORE\n=====================\n";
    while (true) {
        cout << "\nMAIN MENU\n"
             << "  (1) T-shirts\n  (2) Hoodies\n  (3) Jeans\n"
             << "  (4) View cart\n  (5) Checkout\n  (6) Custom printing\n  (0) Exit\n";
        switch (readInt("Select: ", 0, 6)) {
            case 1: browse("tees", "T-shirts"); break;
            case 2: browse("hoodies", "Hoodies"); break;
            case 3: browse("jeans", "Jeans"); break;
            case 4: showCart(); break;
            case 5: checkout(); break;
            case 6: customPrinting(); break;
            case 0: cout << "Thanks for shopping at THREAD&CO!\n"; return 0;
        }
    }
}
