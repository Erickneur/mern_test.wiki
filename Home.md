# ¡Bienvenido a la wiki!

  - [Backend](#backend)

![](https://firebasestorage.googleapis.com/v0/b/eedh-mern-test.appspot.com/o/backend.jpg?alt=media&token=f4cc1554-571b-4117-bdc3-a030fe0a6e49)
  - [Frontend](#frontend)

![](https://firebasestorage.googleapis.com/v0/b/eedh-mern-test.appspot.com/o/frontend.jpg?alt=media&token=cc759a0d-6741-4acb-a974-ab7f5904c172)
## Backend
> API
El API restfull se ha configurado con Express
* Importación de dependencias
```
    const express = require('express');`

    const cors = require('cors');
```
* Definición del puerto
```
    const app = express();`

    const port = process.env.PORT || 5000;
```
* Inicialización del servicio
```
    app.listen(port, () => { console.log(`Server is running on port: ${port}`); });
```
> Conexión a base de datos
* Asignación dirección de conexión y credenciales
```
    const uri = process.env.ATLAS_URI;
    mongoose.connect(uri, { useNewUrlParser: true, useCreateIndex: true });

    const connection = mongoose.connection;
    connection.once('open', () => { console.log("MongoDB database connection established successfully"); })
```
> Endpoints
* Eligiendo la ruta en común de cada endpoint
```
    const officesRouter = require('./routes/offices');
    const usersRouter = require('./routes/users');

    app.use('/offices', officesRouter);
    app.use('/users', usersRouter);
```
* Configuración de un servicio
```
    router.route('/add').post((req, res) => {
        const username = req.body.username;
        const description = req.body.description;
        const phone = Number(req.body.phone);
        const location = req.body.location;

        const newOffice = new Office({
            username,
            description,
            phone,
            location,
        });

        newOffice.save()
            .then(() => res.json('Office added!'))
            .catch(err => res.status(400).json('Error: ' + err));
    });
```
## Frontend
> Rutas
Las rutas se establecen utilizando el objeto Router proveído por React
```
    import React from 'react';
    import { BrowserRouter as Router, Route, Switch } from "react-router-dom";
    import "bootstrap/dist/css/bootstrap.min.css";
    import 'bootstrap/dist/js/bootstrap.bundle.min';

    import Navbar from "./components/navbar.component";
    import OfficesList from "./components/offices_list.component";
    import EditOffice from "./components/edit_office.component";
    import CreateOffice from "./components/create_office.component";
    import CreateUser from "./components/create_user.component";
    import NotFound from "./components/not_found.component";


    function App() {
      return (
        <Router>
          <div className="container">
            <Navbar />
            <br />
            <Switch>
            <Route path="/" exact component={OfficesList} />
            <Route path="/office/edit/:id" component={EditOffice} />
            <Route path="/office/create" component={CreateOffice} />
            <Route path="/user/create" component={CreateUser} />
            <Route component={NotFound} />
            </Switch>
          </div>
        </Router >
      );
    }

    export default App;
```
> Componentes
A continuación se muestra el código necesario para crear un componente en React.
* Navbar
```
    import React, { Component } from 'react';
    import { Link } from 'react-router-dom';

    export default class Navbar extends Component {

      render() {
        return (
          <nav class="navbar navbar-expand-lg navbar-dark bg-dark">
            <a class="navbar-brand" href="/"><img width="50px" class="img-fluid mx-auto" src="https://firebasestorage.googleapis.com/v0/b/eedh-mern-test.appspot.com/o/logo.svg?alt=media&token=9d5700e9-99f0-4ff5-a5d0-6617c5713445"></img></a>
            <button class="navbar-toggler" type="button" data-toggle="collapse" data-target="#navbarNavDropdown" aria-controls="navbarNavDropdown" aria-expanded="false" aria-label="Toggle navigation">
              <span class="navbar-toggler-icon"></span>
            </button>
            <div class="collapse navbar-collapse" id="navbarNavDropdown">
              <ul class="navbar-nav">
                <li class="nav-item">
                  <Link to="/" className="nav-link">Fiscalías</Link>
                </li>
                <li class="nav-item">
                  <Link to="/office/create" className="nav-link">Nueva fiscalía</Link>
                </li>
                <li class="nav-item">
                  <Link to="/user/create" className="nav-link">Nuevo usuario</Link>
                </li>
              </ul>
            </div>
          </nav>

        );
      }
    }
```
* Formulario

    En el código se aprecia cómo establece la comunicación con el backend por cada servicio consumido.

    En el consumo de servicios se aprecia también el tipo de solicitud (GET, POST, PUT, DELETE)
```
import React, { Component } from 'react';
import { Link } from 'react-router-dom';
import axios from 'axios';

export default class CreateOffice extends Component {

  constructor(props) {
    super(props);

    this.onChangeUsername = this.onChangeUsername.bind(this);
    this.onChangeDescription = this.onChangeDescription.bind(this);
    this.onChangePhone = this.onChangePhone.bind(this);
    this.onChangeLocation = this.onChangeLocation.bind(this);
    this.onSubmit = this.onSubmit.bind(this);

    this.state = {
      username: '',
      description: '',
      phone: '',
      location: '',
      users: []
    }
  }

  componentDidMount() {
    axios.get('http://localhost:5000/users')
      .then(response => {
        if (response.data.length > 0) {
          this.setState({
            users: response.data.map(user => user.username),
            username: response.data[0].username
          })
        }
      })
      .catch((error) => {
        console.log(error);
      })
  }

  onChangeUsername(e) {
    this.setState({
      username: e.target.value
    });
  }

  onChangeDescription(e) {
    this.setState({
      description: e.target.value
    });
  }

  onChangePhone(e) {
    this.setState({
      phone: e.target.value
    });
  }

  onChangeLocation(e) {
    this.setState({
      location: e.target.value
    });
  }

  onSubmit(e) {
    e.preventDefault();

    const office = {
      username: this.state.username,
      description: this.state.description,
      phone: this.state.phone,
      location: this.state.location,
    };

    console.log(office);

    axios.post('http://localhost:5000/offices/add', office)
      .then(res => console.log(res.data));
    this.setState({
      username: '',
      description: '',
      phone: '',
      location: ''
    })
  }

  render() {
    return (
      <div>
        <h3>Crear nueva fiscalía</h3>
        <form onSubmit={this.onSubmit}>
          <div className="form-group">
            <label>Usuario: </label>
            <select ref="userInput"
              required
              className="form-control"
              value={this.state.username}
              onChange={this.onChangeUsername}>
              {
                this.state.users.map(function (user) {
                  return <option
                    key={user}
                    value={user}>{user}
                  </option>;
                })
              }
            </select>
          </div>
          <div className="form-group">
            <label>Descripción: </label>
            <input type="text"
              required
              className="form-control"
              value={this.state.description}
              onChange={this.onChangeDescription}
            />
          </div>
          <div className="form-group">
            <label>Teléfono: </label>
            <input
              type="text"
              className="form-control"
              value={this.state.phone}
              onChange={this.onChangePhone}
            />
          </div>
          <div className="form-group">
            <label>Ubicación: </label>
            <input
              type="text"
              className="form-control"
              value={this.state.location}
              onChange={this.onChangeLocation}
            />
          </div>

          <div className="form-group">
            <input type="submit" value="Crear fiscalía" className="btn btn-primary" />
          </div>
        </form>
      </div>
    )
  }

}
```