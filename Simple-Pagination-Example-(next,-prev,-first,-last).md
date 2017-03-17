```import React from 'react';
import Relay from 'react-relay';

class App extends React.Component {
  constructor(props) {
    super(props);
    this._handleLast = this._handleLast.bind(this);
    this._handleFirst = this._handleFirst.bind(this);
    this._handleNext = this._handleNext.bind(this);
    this._handlePrev = this._handlePrev.bind(this);
    this._handleLenChange = this._handleLenChange.bind(this);
  }
  _handleLenChange(e) {
    const len = e.target.value;
    if (len > 0) {
      if (this.props.relay.variables.first) {
        this.props.relay.setVariables({ first: len });
      } else if (this.props.relay.variables.last) {
        this.props.relay.setVariables({ last: len });
      }
    }
  }
  _handleFirst(ind) {
    this.props.relay.setVariables({
      first: 4,
      last: null,
      after: null,
      before: null
    });
  }
  _handleLast() {
    this.props.relay.setVariables({
      first: null,
      last: 4,
      after: null,
      before: null,
    });
  }
  _handlePrev() {
    if (this.props.viewer.friends.pageInfo.hasPreviousPage) {
      console.log('hasPreviousPage', this.props.viewer.friends.pageInfo.hasPreviousPage);
    }
      this.props.relay.setVariables({
        first: null,
        last: 4,
        after: null,
        before: this.props.viewer.friends.pageInfo.startCursor,
      });
  }
  _handleNext() {
    if (this.props.viewer.friends.pageInfo.hasNextPage) {
      this.props.relay.setVariables({
        first: 4,
        last: null,
        after: this.props.viewer.friends.pageInfo.endCursor,
        before: null,
      });
    }
  }
  render() {
    return (
      <div>
        <h1>User {this.props.viewer.name}</h1>
        <h2>Widget list</h2>
        <ul>
          {this.props.viewer.widgets.edges.map(edge =>
            <li key={edge.node.id}>{edge.node.name} (ID: {edge.node.id})</li>
          )}
        </ul>
        <h2>Friends list</h2>
        <input type="number" onChange={this._handleLenChange}></input>
        <button onClick={this._handleFirst}>First</button>
        <button onClick={this._handlePrev}>Previous</button>
        <button onClick={this._handleNext}>Next</button>
        <button onClick={this._handleLast}>Last</button>
        <ul>
          {this.props.viewer.friends.edges.map(edge =>
            <li key={edge.node.id}>{edge.node.firstName} {edge.node.lastName}</li>
          )}
        </ul>
      </div>
    );
  }
}

export default Relay.createContainer(App, {
  initialVariables: {
    first: 4,
    after: null,
    before: null,
    last: null,
  },
  fragments: {
    viewer: () => Relay.QL`
    fragment on User {
      name,
      friends(first: $first, last: $last, after:$after, before:$before) {
        pageInfo {
          hasNextPage
          hasPreviousPage
          startCursor
          endCursor
        },
        edges {
          node {
            id,
            firstName,
            lastName
          }
        }
      },
      widgets (first: 5) {
        edges {
          node {
            id
            name
          }
        }
      }
    }
    `,
  },
});
```