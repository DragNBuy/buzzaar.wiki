# Buzzaar Frontend Documentation  

This guide will help you set up and run the frontend for the Buzzaar project.

## Prerequisites  
- [Node.js](https://nodejs.org/) (LTS version recommended)  
- [npm](https://www.npmjs.com/) (comes with Node.js)  
- [Angular CLI](https://angular.io/cli) installed globally:  
  ```bash
  npm install -g @angular/cli
  ```

---

## Installation Steps  

### 1. Clone the Repository  

```bash  
git clone git@github.com:DragNBuy/buzzaar-ui.git  
```  

### 2. Navigate to the Frontend Directory  

```bash  
cd buzzaar-ui
```  

### 3. Install Dependencies  

Run the following command to install all required npm packages:  

```bash  
npm install  
```  

---

## Running the Project  

### 4. Start the Development Server  

To start the Angular development server, run:  

```bash  
ng serve  
```  

By default, the app will be accessible at [http://localhost:4200/](http://localhost:4200/).  

### 5. Run with a Custom Port  

If you want to run the app on a different port, use:  

```bash  
ng serve --port 4500  
```  

---

## Build the Project  

### 6. Build for Production  

To create a production-ready build, use:  

```bash  
ng build --prod  
```  

This will generate optimized files in the `dist/` directory.  

---

## Environment Configuration  

### 7. Configure Environment Variables  

Create environment-specific files in the `src/environments` folder:  

- **For Development**: `environment.ts`  
- **For Production**: `environment.prod.ts`  

Example `environment.ts`:  
```typescript  
export const environment = {  
  production: false,  
  apiBaseUrl: 'http://localhost:3000/api',  
};  
```  

Example `environment.prod.ts`:  
```typescript  
export const environment = {  
  production: true,  
  apiBaseUrl: 'https://api.buzzaar.com',  
};  
```  

---

## Tips  

- Use [nvm](https://github.com/nvm-sh/nvm) to manage Node.js versions.  
- Install [Prettierd](https://github.com/fsouza/prettierd) for consistent code formatting.  
